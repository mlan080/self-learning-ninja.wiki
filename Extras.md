![](nginx)### Json 
lightweight data interchange format
collection of name value/pairs referred to as an object, hash table, struct, 
An ordered list of values

Parsing JSON 
require 'json'

my_hash = JSON.parse('{"hello": "goodbye"}')
puts my_hash["hello"] => "goodbye"

' ' this converts string into a hash

Generating JSON 
require 'json'
puts {:hello => "goodbye"}.to_json => "{\"hello\":\"goodbye\"}"

### Self 
https://www.jimmycuadra.com/posts/self-in-ruby/

gives you access to the current object
obj,meth #sending the meth message to the obj and obj is responding. self.obj