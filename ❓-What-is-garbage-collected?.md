What is garbage collected or not ?

| 🐕 | garbage collected?  |
|----------------|-------------|
| integers | no because not allocated? |
| booleans | no because not allocated? |
| nil | no because not allocated? |
| strings | yes |
| symbols | [it depends?](https://www.sitepoint.com/symbol-gc-ruby-2-2/) |
| constants | *If you remove a constant, the object it points to will be GC'd. But constants aren't really a type of object, it's just a name.* [source](https://github.com/benoittgt/understand_ruby_memory/issues/2) |
| freeze objects | yes |
| arrays | yes? |
| hashes | yes? |
| what else? | ? |