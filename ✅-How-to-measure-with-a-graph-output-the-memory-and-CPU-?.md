Sometimes it's good to display memory and CPU consumption over time. There is a nice tool for that called [psrecord](https://github.com/astrofrog/psrecord) + matplotlib.

Here is an example:

```ruby
child_pid = spawn "psrecord #{Process.pid} --plot plot_#{Time.now.strftime('%H_%M_%S')}.png"

a = []
10_000_000.times { |i| a << i.to_s }

puts Process.kill('SIGINT', child_pid)
puts "continue scripting"
```

![graph](https://user-images.githubusercontent.com/8417720/47589001-38f1d880-d968-11e8-824c-9a1735f6991a.png)

On OSX you can also use `malloc_history` then process the result with R. See https://github.com/ruby/ruby/pull/2029#issuecomment-442204121