
```ruby
# this is a single line comment

=begin
here can be multiple line comment
=end

print "Enter a Value: "
first_number = gets.to_i # 转换成整数
print "Enter another Value: "
second_number = gets.to_i
puts first_num.to_s + " + " + second_num.to_s + " = " + (first_number + second_number).to_s # 转换成字符串

# Arithmetic Operators
+ - * / %

puts 1.class
puts "abc".class
puts ["a","b","c"].calss

# CONSTANT
A=3.1415926

# File
write_handler = File.new("test.txt", "w")
write_handler.puts("Hello ruby file").to_s
write_handler.close

data_from_file=File.read("test.txt")
puts "Data from File: " + data_from_file
```


循环语句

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