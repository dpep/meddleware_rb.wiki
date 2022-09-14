## DSL

```ruby
use(middleware, &block)
```
Add a middleware to the chain.
* `middleware` - a class, instance, or Proc.  Must implement `.call`.
* `block` - optional block, which is either passed to the middleware constructor or used as middleware.


```ruby
prepend(middleware, &block)
```
Prepend a middleware to the chain.


```ruby
after(target, middleware, &block)
```
Add a middleware to the chain, after the specified target.  If the target can not be found, simply append.


```ruby
before(target, middleware, &block)
```
Add a middleware to the chain, before the specified target.  If the target can not be found, simply prepend.


```ruby
remove(middleware)
```
Remove a middleware from the chain.


```ruby
replace(target, middleware)
```
Replace one middleware for another.
