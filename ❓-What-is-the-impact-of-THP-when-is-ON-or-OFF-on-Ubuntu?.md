Discussion started with a tweet from [Jacob Matthews](https://twitter.com/jashmatthews/status/953612553711767552):

> I think the way THP and Ruby interact isn't well documented anywhere. Ubuntu and Red Hat both come with THP on by default, so pages are actually 2MB not 4kb. With THP on, filling/marking the Ruby heap in my ~250MB production Ruby process causes 170MB of copying. Disabled it's 70.

