
## General

```ruby
cdq.setup                # Load the whole system

cdq.contexts.current     # The currently-active NSManagedObjectContext
cdq.contexts.all         # See all contexts on the stack
cdq.contexts.new(type)   # Create a new context and push it onto the stack

cdq.save                 # Save all contexts on the stack
```

## Queries

```ruby
Author.where(:name).eq("Emily")
Author.where(:name).not_equal("Emily")
Author.limit(1)
Author.offset(10)
Author.where(:name).contains("A").offset(10).first

# Conjuctions
Author.where(:name).contains("Emily").and.contains("Dickinson")
Author.where(:name).starts_with("E").or(:pubcount).eq(1)

# Nested Conjuctions
Author.where(:name).contains("Emily").and(cdq(:pubcount).gt(100).or.lt(10))
```

## Operators

Many short-form operators also have verbose equivalents.

```
eq (equal)                        
ne (not_equal)                    
lt (less_than)                    
le (less_than_or_equal)           
gt (greater_than)                 
ge (greater_than_or_equal)        
contains
matches
in
begins_with
ends_with
between
```

## Accessors

These methods pull you out of CDQ-land and return actual objects or values.
They go at the end of a query or scope and will force execution.

```
array (to_a)
first
map
each
[]
```
