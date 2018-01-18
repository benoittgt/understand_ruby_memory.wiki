>[*"Not every object requires allocation"*](https://youtu.be/gtQmWk8mCRs?list=PLXvaGTBVk36uIVBGKI72vqd9BFcMmPFI7&t=1869)

  From [Aaron Patterson - Defragging Ruby, RubyConfBY 2017](https://youtu.be/6U5QIxNOVoM?t=963) talk. Aaron Patterson point to `gc.c` file from ruby source code, and look at object_id.

  ```
   *  Note: that some objects of builtin classes are reused for optimization.
   *  This is the case for immediate values and frozen string literals.
   *
   *  Immediate values are not passed by reference but are passed by value:
   *  +nil+, +true+, +false+, Fixnums, Symbols, and some Floats.
   *
   *      Object.new.object_id  == Object.new.object_id  # => false
   *      (21 * 2).object_id    == (21 * 2).object_id    # => true
   *      "hello".object_id     == "hello".object_id     # => false
   *      "hi".freeze.object_id == "hi".freeze.object_id # => true
 ```

 And from an email of Koichi Sasada.

 > Ruby has internal types and all objects are belong to only one type.

 > The followings are all types.
  *from include/ruby/ruby.h*
  ```c
  #define T_NONE   RUBY_T_NONE
  #define T_NIL    RUBY_T_NIL
  #define T_OBJECT RUBY_T_OBJECT
  #define T_CLASS  RUBY_T_CLASS
  #define T_ICLASS RUBY_T_ICLASS
  #define T_MODULE RUBY_T_MODULE
  #define T_FLOAT  RUBY_T_FLOAT
  #define T_STRING RUBY_T_STRING
  #define T_REGEXP RUBY_T_REGEXP
  #define T_ARRAY  RUBY_T_ARRAY
  #define T_HASH   RUBY_T_HASH
  #define T_STRUCT RUBY_T_STRUCT
  #define T_BIGNUM RUBY_T_BIGNUM
  #define T_FILE   RUBY_T_FILE
  #define T_FIXNUM RUBY_T_FIXNUM
  #define T_TRUE   RUBY_T_TRUE
  #define T_FALSE  RUBY_T_FALSE
  #define T_DATA   RUBY_T_DATA
  #define T_MATCH  RUBY_T_MATCH
  #define T_SYMBOL RUBY_T_SYMBOL
  #define T_RATIONAL RUBY_T_RATIONAL
  #define T_COMPLEX RUBY_T_COMPLEX
  #define T_IMEMO  RUBY_T_IMEMO
  #define T_UNDEF  RUBY_T_UNDEF
  #define T_NODE   RUBY_T_NODE
  #define T_ZOMBIE RUBY_T_ZOMBIE
  ```

  > We call types as T_xxx.

  ```
  Internal:
     T_NONE (reserved, not used)
     T_DATA
     T_IMEMO
     T_NODE
     T_ZOMBIE

  Not allocated:
     T_NIL (nil)
     T_FIXNUM (small integers)
     T_TRUE (true)
     T_FALSE (false)
     T_UNDEF (internal use)

  Allocated (normal)
     T_OBJECT
     T_CLASS
     T_ICLASS (internal use, to implement Module#include)
     T_MODULE
     T_FLOAT (now Ruby has flonum tech so that most of Float values
              are not allocated on 64 bit CPU)
     T_STRING
     T_REGEXP
     T_ARRAY
     T_HASH
     T_STRUCT
     T_BIGNUM (Integer representation)
     T_FILE
     T_MATCH
     T_SYMBOL (there are two symbols: allocated or not allocated)
     T_RATIONAL
     T_COMPLEX
  ```