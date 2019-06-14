loop
> display even number from 0 to 100
```ruby
x=0

loop do
  x += 1

  next unless (x % 2) == 0
  puts x
  
  break if x >= 100
end
```