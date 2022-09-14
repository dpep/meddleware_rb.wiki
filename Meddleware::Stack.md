Methods to add, remove, and execute middleware.


***
```ruby
call(*args, &block)
```
Execute the middleware chain.
* `args` - any arguments that should be passed through.
* `block` - a final block that should be executed and whose returned value is passed back up the chain.


***
### Helpers


```ruby
include?(middleware)
```
Check if middleware has been added to the chain.


```ruby
count
```
Returns the chain count.


```ruby
clear
```
Clears the chain of middleware.


```ruby
empty?
```
Checks whether the chain is empty.
