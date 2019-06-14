
```ruby
# this is a single line comment

=begin
multiple line comment
=end

puts # 换行
print # 不换行

print "Enter a Value: "
first_number = gets.to_i # 转换成整数
print "Enter another Value: "
second_number = gets.to_i
puts first_num.to_s + " + " + second_num.to_s + 
" = " + (first_number + second_number).to_s # 转换成字符串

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

# 加载其它的可执行rb文件

load "otherRubyFile.rb"

# 条件运算符

Comparison: ==  !=  <  >  <=  >=
Logical: && || ! and or not

puts 5 <=> 10  # -1
puts 5 <=> 5   # 0
puts 10 <=> 5  # 1

age = 12
if (age >= 5) $=&& (age <= 6)
  puts "You are in Kindergarten"
elsif (age >= 7) && (age <= 13)
  puts "You are in the middle school"
  puts "Yeah"
else
  puts "Stay Home"
end

unless age > 4
  puts "no school"
else
  puts "go to school"
end

puts "you are young" if age < 30

print "Enter Greeting: "
greeting = gets.chomp

case greeting
when "French","french"
  puts "Bojour"
  exit
when "Spanish", "spanish"
  puts "Hola"
  exit
else "English"
  puts "Hello"
end

puts (age >= 50) ? "old" : "young"

```


#循环语句

> display even number from 0 to 100

```ruby
x=0
loop do
  x += 1
  next unless (x % 2) == 0
  puts x
  break if x >= 100
end

y=1
while y<=10
  y+=1
  next unless(y % 2)==0
  puts y
end

a=1
until a >= 10
  a += 1
  next unless (a  % 2) == 0
  puts a
end

numbers = [1,2,3,4,5]
for number in numbers
  puts "#{number}, "
end

groceries=["bananas", "sweet potatoes", "pasta", "tomatoes"]
groceries.each do |food|
  puts "Get some #{food}"
end

(0..5).each do |i|
  puts "# #{i}"
end

# Function
def add_nums(num_1, num_2)
  return num_1.to_i + num_2.to_i
end

puts add_nums(3,4)


x=1
def change_x(x)
  x=4
end
change_x(x)
puts "x = #{x}" # the result is 1 函数内部不会改变外部变量的值


# 异常

print "Enter a Number"
first_num = gets.to_i
print "Enter another Number"
second_num = gets.to_i

begin
  answer = first_num / second_num

rescue
  puts "You can't divide by zero"
  exit
end

puts "#{first_num} / #{second_num} = #{answer}"


age = 12
def check_age(age)
  raise ArgumentError, "Enter Positive Number" unless age>0
end

begin
  check_age(-1)
rescue ArgumentError
  puts "That is an impossible age"
end


# String

single quote and double quote:
puts "Add them #{4+5}\n\n"
puts 'Add them #{4+5}\n\n'

output result:
Add them 9

Add them #{4+5}\n\n

> multi line string

multiline_string= <<EOM
This is a very long string
that contains interpolation
like #{4+5} \n\n
EOM

puts multiline_string



```