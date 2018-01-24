Please read https://tenderlovemaking.com/2018/01/23/reducing-memory-usage-in-ruby.html first.

### TL;DR

Thanks to the [nice commit body](https://github.com/ruby/ruby/commit/07ac58747f84412ea476b911fd25219093c581ed) of Charlie Somerville. `optfreeze` does : 
> push a frozen string literal without allocating a new object if String#freeze is not overriden

### Long version

If we check with irb the difference between frozen string and normal string:

```ruby
2.4.1 :001 > insns = RubyVM::InstructionSequence.compile '"hello world".freeze'
 => <RubyVM::InstructionSequence:<compiled>@<compiled>>
2.4.1 :002 > puts insns.disasm
== disasm: #<ISeq:<compiled>@<compiled>>================================
0000 trace            1                                               (   1)
0002 opt_str_freeze   "hello world"
0004 leave
 => nil
2.4.1 :003 > insns = RubyVM::InstructionSequence.compile '"hello world"'
 => <RubyVM::InstructionSequence:<compiled>@<compiled>>
2.4.1 :004 > puts insns.disasm
== disasm: #<ISeq:<compiled>@<compiled>>================================
0000 trace            1                                               (   1)
0002 putstring        "hello world"
0004 leave
 => nil
```
When we don't freeze: 

```c
/* put string val. string will be copied. */
DEFINE_INSN
putstring
(VALUE str)
()
(VALUE val)
{
    val = rb_str_resurrect(str);
}
```

But when we freeze a string we jump to [`opt_str_freeze`](https://github.com/ruby/ruby/blob/36d91068ed9297cb792735f93f31d0bf186afeec/insns.def#L718-L730)`:

```c
DEFINE_INSN
opt_str_freeze
(VALUE str)
()
(VALUE val)
{
    if (BASIC_OP_UNREDEFINED_P(BOP_FREEZE, STRING_REDEFINED_OP_FLAG)) {
    val = str;
    }
    else {
    val = rb_funcall(rb_str_resurrect(str), idFreeze, 0);
    }
}
```
## Explain `opt_str_freeze`

Method signature is similar to `putstring`, so as Tenderlove said; method *has one operand called `str` which is of type `VALUE`, and one return value called `val` which is also of type `VALUE`*.

### `if`

* `BASIC_OP_UNREDEFINED_P` [is defined in `vm_core.h`](https://github.com/ruby/ruby/blob/d3173f4b13786005654490eb9b33ada8a218a80d/vm_core.h#L631). 
```c
#define BASIC_OP_UNREDEFINED_P(op, klass) (LIKELY((GET_VM()->redefined_flag[(op)]&(klass)) == 0))
```
It takes : 
- a `op` which is `BOP_FREEZE`, as *Basic Operation*. But what it means?
- a `klass` which is `STRING_REDEFINED_OP_FLAG` ([source](https://github.com/ruby/ruby/blob/0542d61e2717a3b8e1e4a2972bd32385a036cab8/vm_core.h#L619)). But what it means?

* [`LIKELY`](https://kernelnewbies.org/FAQ/LikelyUnlikely) how is : 
> an instruction to the compiler to emit instructions that will cause branch prediction to favor the "likely" side of a jump instruction. This can be a big win, if the prediction is correct it means that the jump instruction is basically free and will take zero cycles. On the other hand, if the prediction is wrong, then it means the processor pipeline needs to be flushed and it can cost several cycles. So long as the prediction is correct most of the time, this will tend to be good for performance. *[source](https://stackoverflow.com/a/109721/2747638)*

* `GET_VM()` seems to get the VM of the current thread? https://github.com/ruby/ruby/commit/b0d79e1072a72b6d23c70bec313d36c9cb8f8124

* `redefined_flag[(op)]&(klass)` seems to check if the `String#freeze` is not overriden?

### Else

* `rb_funcall(rb_str_resurrect(str), idFreeze, 0);`
> The first argument is the receiver. The next is the ID for the method name. The third argument is the number of method arguments, which is needed since rb_funcall() is a varargs function. [source](https://silverhammermba.github.io/emberb/c/)

`rb_str_resurrect` was used in `putstring` and it duplicates the string. https://github.com/ruby/ruby/blob/36d91068ed9297cb792735f93f31d0bf186afeec/string.c#L1520-L1525

So with all of that, this line call freeze method on duplicated string. So it freeze the string if it's not already done and it returns the new object.