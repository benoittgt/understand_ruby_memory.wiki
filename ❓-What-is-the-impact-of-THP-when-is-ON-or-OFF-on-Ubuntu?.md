Discussion started with a tweet from [Jacob Matthews](https://twitter.com/jashmatthews/status/953612553711767552):

> I think the way THP and Ruby interact isn't well documented anywhere. Ubuntu and Red Hat both come with THP on by default, so pages are actually 2MB not 4kb. With THP on, filling/marking the Ruby heap in my ~250MB production Ruby process causes 170MB of copying. Disabled it's 70.

#### What could be the impact of THP ON and OFF on Ubuntu or Red Hat?

...

#### Resources:
- [Copy-on-write friendly Python garbage collection](https://engineering.instagram.com/copy-on-write-friendly-python-garbage-collection-ad6ed5233ddf)
- [Dismissing Python Garbage Collection at Instagram](https://engineering.instagram.com/dismissing-python-garbage-collection-at-instagram-4dca40b29172)
- [Redis latency spikes and the Linux kernel: a few more details](http://antirez.com/news/84)
- [What are side-effects / cons of Disabling Transparent Huge Pages(THP)?](https://stackoverflow.com/questions/42525327/what-are-side-effects-cons-of-disabling-transparent-huge-pagesthp)