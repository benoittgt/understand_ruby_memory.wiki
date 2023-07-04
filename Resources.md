## Resources

#### Blog post, gist, google doc :
* The Definitive Guide to Ruby Heap Dumps by Richard Schneeman ([part 1](https://blog.codeship.com/the-definitive-guide-to-ruby-heap-dumps-part-i/), [part 2](https://blog.codeship.com/the-definitive-guide-to-ruby-heap-dumps-part-ii/))
* [How I spent two weeks hunting a memory leak in Ruby by Oleg Dashevskii](http://www.be9.io/2015/09/21/memory-leak/)
* [What I Learned About Hunting Memory Leaks in Ruby 2.1 by Peter Wagenet](http://blog.skylight.io/hunting-for-leaks-in-ruby/)
* [How to debug Ruby memory issues by Callum Dryden](http://eng.rightscale.com/2015/09/16/how-to-debug-ruby-memory-issues.html)
* [Incremental Garbage Collection in Ruby 2.2 by Koichi Sasada](https://engineering.heroku.com/blogs/2015-02-04-incremental-gc/)
* [Ruby Hacking Guide by many good people](https://ruby-hacking-guide.github.io/)
* [Demystifying the Ruby GC by Sam Saffron](https://samsaffron.com/archive/2013/11/22/demystifying-the-ruby-gc)
* [Finding a Ruby memory leak using a time analysis by wvengen](https://gist.github.com/wvengen/f1097651c238b2f7f11d)
* [Google doc with Ruby memory Model](https://docs.google.com/document/d/1pVzU8w_QF44YzUCCab990Q_WZOdhpKolCIHaiXG-sPw/edit#heading=h.gh0cw4u6nbi5)
* [Ruby 2.2.X AWS SDK memory leak by Johan Lundahl](https://gist.github.com/quezacoatl/7657854f371edcb5d8e6)
* [Ruby 2.1: objspace.so by Aman Gupta](http://tmm1.net/ruby21-objspace/)
* [Ruby Under The Hood: Memory Layout of an Object by	Jesus Castello](http://www.blackbytes.info/2017/04/memory-layout-of-an-object/)
* [The Fastest Way to Generate a Heap Dump on Heroku by Richard Schneeman](https://www.schneems.com/2017/05/01/the-fastest-way-to-generate-a-heap-dump-on-heroku/)
* [The Limits of Copy-on-write: How Ruby Allocates Memory
](https://brandur.org/ruby-memory)
* [Malloc Can Double Multi-threaded Ruby Program Memory Usage](https://www.speedshop.co/2017/12/04/malloc-doubles-ruby-memory.html)
* [Reducing Memory Usage in Ruby by Tenderlove](https://tenderlovemaking.com/2018/01/23/reducing-memory-usage-in-ruby.html)
* [Tracking Object Allocation in Ruby by Jesus Castello](https://blog.codeship.com/tracking-object-allocations-in-ruby/)
* [Spying on a Ruby process's memory allocations with eBPF by Julia Evans](https://jvns.ca/blog/2018/01/31/spying-on-a-ruby-process-s-memory-allocations/)
* [CRuby Memory Slots: See Them, Tweak Them, Make Them Fast by Noah Gibbs](https://engineering.appfolio.com/appfolio-engineering/2018/1/2/how-ruby-uses-memory)
* [Speeding up Ruby with Shared Strings by Tenderlove](https://tenderlovemaking.com/2018/02/12/speeding-up-ruby-with-shared-strings.html)
* [The Path[name] to discovering a memory leak in Ruby by Nicholas LaMuro](http://manageiq.org/blog/2018/02/the-pathname-to-discovering-a-memory-leak-in-ruby/)
* [Reducing string duplication in Ruby by Sam Saffron](https://samsaffron.com/archive/2018/02/16/reducing-string-duplication-in-ruby)
* ["Ruby Memory Usage Vocab Explained" by Allison McMillan](daydreamsinruby.com/ruby-memory-usage-terms-explained)
* [Ruby's external malloc problem by Sam Saffront](https://samsaffron.com/archive/2018/06/13/ruby-x27-s-external-malloc-problem)
* [Memory Management in C Extensions – Part 1 (paid)](https://www.rubytapas.com/2018/09/17/rubytapas_anchovy_toasts_with_jeremy_evans_1/)
* [How we halved our memory consumption in Rails with jemalloc by Carmen Chung](https://medium.com/rubyinside/how-we-halved-our-memory-consumption-in-rails-with-jemalloc-86afa4e54aa3)
* [Ruby memory, ActiveRecord and Draper by Benoit Tigeot](https://medium.com/appaloosa-store-engineering/ruby-memory-activerecord-and-draper-64f06abeeb34)
* [Finding Ruby Performance Hotspots via Allocation Stats by Justin Collins](https://blog.presidentbeef.com/blog/2018/11/28/finding-ruby-performance-hotspots-via-allocation-stats/)
* [What causes Ruby memory bloat? by Hongli Lai](https://www.joyfulbikeshedding.com/blog/2019-03-14-what-causes-ruby-memory-bloat.html)
* [Benchmarks for GC Compactor by Aaron Patterson](https://gist.github.com/tenderlove/99112e9fcc85d9c6c7d9d0ea40063fc6)
* [Instance Variable Performance by Aaron Patterson](https://tenderlovemaking.com/2019/06/26/instance-variable-performance.html)
* [Why does my App's Memory Use Grow Over Time?
 by Richard Schneeman](https://www.schneems.com/2019/11/07/why-does-my-apps-memory-usage-grow-asymptotically-over-time/)
* [Tracking a Ruby memory leak in 2021 by Ulysse BUONOMO
Ulysse BUONOMO](https://medium.com/klaxit-techblog/tracking-a-ruby-memory-leak-in-2021-9eb56575f731)
* [Garbage Collection in Ruby](https://blog.peterzhu.ca/notes-on-ruby-gc/) by Peter Zhu

#### Tools:
* https://github.com/SamSaffron/memory_profiler
* https://github.com/schneems/heapy
* https://github.com/tmm1/rbtrace
* https://github.com/jondot/benchmark-ipsa
* https://github.com/schneems/derailed_benchmarks/
* https://github.com/tmm1/stackprof
* http://tenderlove.github.io/heap-analyzer/
* https://github.com/michaelherold/benchmark-memory
* https://github.com/ko1/allocation_tracer/
* https://github.com/srawlins/allocation_stats
* https://github.com/rbspy/rbspy
* https://github.com/schneems/get_process_mem
* https://github.com/tenderlove/allocation_sampler
* https://github.com/astrofrog/psrecord (see demo [here](https://github.com/benoittgt/understand_ruby_memory/wiki/%E2%9C%85-How-to-measure-with-a-graph-output-the-memory-and-CPU-%3F))
* [malloc_history](https://developer.apple.com/library/archive/documentation/Performance/Conceptual/ManagingMemory/Articles/FindingPatterns.html) on OSX ([demo by Tenderlove](https://github.com/ruby/ruby/pull/2029#issuecomment-442204121) with R behind to display result as a graph)
* [Tool for dumping the ptmalloc2 heap into a file](https://github.com/FooBarWidget/heap_dumper_visualizer)
* https://github.com/DmitryTsepelev/io_monitor

#### Learn with PR comments and ruby issues:
* [Demonstrates that a non-retained object is sometimes still present in the heap](https://github.com/schneems/heap_problem/pull/1)
* [Documenting Ruby memory model](https://bugs.ruby-lang.org/issues/12020)
* [Decreased Object Allocation in Pathname.rb](https://bugs.ruby-lang.org/issues/11375)
* [Derailed benchmark explanations](https://github.com/schneems/derailed_benchmarks/issues/62)
* [libgit2/rugged - Memory leak caused by diffs?](https://github.com/libgit2/rugged/issues/695#issuecomment-308582965)

#### Book :
* [Ruby under microscope](http://patshaughnessy.net/ruby-under-a-microscope)
* [Rails speed book](https://www.railsspeed.com/)

#### Videos:

Youtube video playlist : https://www.youtube.com/playlist?list=PLXvaGTBVk36uIVBGKI72vqd9BFcMmPFI7

#### Audio:
* [Bikeshed episode with Aaron Patterson about Ruby and Rails upgrades, and the goal of making Ruby 3 three times faster than Ruby 2](http://bikeshed.fm/111)

##### Other than youtube :
* [GoRuCo 2010 - Aman Gupta - memprof: the ruby level memory profiler](https://vimeo.com/12748731)