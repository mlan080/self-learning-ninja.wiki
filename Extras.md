### Json 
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