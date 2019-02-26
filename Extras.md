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

### Self 
https://www.jimmycuadra.com/posts/self-in-ruby/

gives you access to the current object
obj,meth #sending the meth message to the obj and obj is responding. self.obj

### Nginx and google storage
https://user-images.githubusercontent.com/8596475/51429844-6ff82300-1c13-11e9-8c0d-873065acdafd.png
HTTP load balancing allows you to route your traffic through a single IP and distribute it across multiple backends.

NGINX is a load balancer installed on a single compute engine instance

### DNS server and IP 
DNS is a computer server that contains the DB of public IPs and their hostnames. converts google.com to 151.153.145

My computer sends request to DNS server and responses with IP address 

### Database
SSH tunneling - 

Google compute engine - Virtual machine 


Rails routing from the outside in 
GET/Patient/17
get '/patients/:id', to 'patients#show - it asks the router to match it to the controller action 

in the controller
@patient = Patient.find(params[:id])

in the view 
<%= link_to 'Patient Record', patient_path(@patient) %>

#dig 
retrieves a value from the array/hash given a set of keys if no value is found it returns nil

#delegate method 
can use in your class to delegate a specific method to an associate object
