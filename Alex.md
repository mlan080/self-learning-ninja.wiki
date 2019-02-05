### # **3 Built-in types**
### What is the difference between Strings and Symbol? 
Multiple symbols representing the same value so have the same object_id. Create one object per symbol
symbols use less memory
- Unique idenfiers that are code not data (string)
- Same object id so each symbols refers to the same object
### What is the difference between Arrays and Hashes?
Arrays - an object that stores other objects
words = ["one", "two", "three"] #variable to store our array
words << "four" #add element to end of array using shovel operator
puts words[3]
Methods - add behaviour for a particular type of object
**refer to examples** 
### Add elements
### Remove elements
### Access elements
### Iterate through elements
### Handful of methods from Enumerable
### #all?
### #any?
### #collect` / `#map`
### #each_with_index and #each_with_object
### #inject / #reduce
### #select and #reject
### #uniq

### # **implement <=> operator for #min #max #sort**
### # **Able to determine whether an object is able to respond to a specific method**

### # **4 Simple methods (actually functions: not within a class)**
### # **Able to define your own methods**
### # **arguments: standard way, optional arguments, keyword arguments and variable arguments**
Arguments - extra info an object needs
new method of the class object creates a new instance object then invokes the initialize method on that instance.
def initialize(x,y)
@x, @y = x, y
takes two values we've stored in local variables and assigns them to instance variables (@). These instance variables belong to the object self refers to. Each instance of Point class has own copy of these variables
Instance variables of an object can only be accessed by the instance method of that object

name = "Ruby Monstas"
name.prepend("Oh, hello, ")
=> "Oh, hello, Ruby Monstas"

predicate methods return true or false

Optional parameters - 
1. Receive as an array 
def some_func(*args)
  puts args.count
end

some_func("x", nil)
# 2

2. Receive as a hash 
def some_func(**args)
  puts args.count
end

some_func(a: "x", b: nil)
# 2

Keyword
def some_func(**args)
  puts args.count
end

some_func(a: "x", b: nil)
# 2
5.between?(1, 10)
=> true
### # **return value**

### # **5 Control Flow** - Inside examples 
### # **if/else**
### # **case statement**
### # **loops: each, while**
### # **raise and handle errors**
Raise, Rescue, Begin, end
### # **add control-flow to your methods**

### # **6 Objects and Methods**
### # **Understand the difference between instances and classes**
class SayHello
  def self.from_the_class
    "Hello, from a class method"
  end

  def from_an_instance
    "Hello, from an instance method"
  end
end

>> SayHello.from_the_class
=> "Hello, from a class method"

>> SayHello.from_an_instance
=> undefined method `from_an_instance' for SayHello:Class


>> hello = SayHello.new
>> hello.from_the_class
=> undefined method `from_the_class' for #<SayHello:0x0000557920dac930>

>> hello.from_an_instance
=> "Hello, from an instance method"

#cannot call an instance method on the class itself and cannot call a class method on the instance 
### # **Define your own classes**
### # **Able to write and apply instance methods effectively**
### # **Able to write and apply class methods effectively**
### # **Able to write constructors (def initialize)**
### # **with and without arguments**
### # **Inheritance**
Objects inherit methods from their classes so concreate strings have same methods as they're instantiated from the same class
### # **Inherit methods from parents**
### # **Overwrite parents' methods**

### # **7 scope and visibility**
### # **local, instance and class variables (forget about global)**
### # **self**
class Point
attr_reader :x :y

def self.sum(*points)
x = y = 0
end

self uses the DRY (don't repeat yourself) principle.
### # **define and access Constants**

### # **8 Modules**
Grouping together classes, methods and constants, providing a namespace/sandbox for methods and constants can play without worrying about being stepped on by other methods/constants

Embed modules into a class by using 
`include modulename`
### # **Static methods**
### # **Use modules to share class methods**
class sample can access all 4 methods a1, a2, b1, b2
module A
   def a1
   end
   def a2
   end
end
module B
   def b1
   end
   def b2
   end
end

class Sample
include A
include B
   def s1
   end
end

samp = Sample.new
samp.a1
samp.a2
samp.b1
samp.b2
samp.s1
### # **Use modules to share instance methods**
module inherits instance methods from whatever class is under it 