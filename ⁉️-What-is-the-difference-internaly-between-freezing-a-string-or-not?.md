Please read https://tenderlovemaking.com/2018/01/23/reducing-memory-usage-in-ruby.html first.

If we check in irb the difference between frozen string or normal string:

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
Whe we don't freeze we do : 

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

But when we freeze a string we jump to https://github.com/ruby/ruby/blob/36d91068ed9297cb792735f93f31d0bf186afeec/insns.def#L718-L730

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
### Explain `opt_str_freeze`

Method signature is similar to `putstring, so as Tenderlove said; method *has one operand called `str` which is of type `VALUE`, and one return value called `val` which is also of type `VALUE`*.
`BASIC_OP_UNREDEFINED_P` [is defined in `vm_core.h`](https://github.com/ruby/ruby/blob/d3173f4b13786005654490eb9b33ada8a218a80d/vm_core.h#L631). 
```c
#define BASIC_OP_UNREDEFINED_P(op, klass) (LIKELY((GET_VM()->redefined_flag[(op)]&(klass)) == 0))
```
It takes `op` which is ??? and `klass` which is ???. 

[`LIKELY`](https://kernelnewbies.org/FAQ/LikelyUnlikely) t

For me this method check we already have the same object defined?