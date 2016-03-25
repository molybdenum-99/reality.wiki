```ruby
require 'reality'
include Reality
```

Main concept of Reality is **entity**.

```ruby
e = Entity('Iceland')
```

This statement creates `Entity` instance _and_ loads its data from
data sources. Now, you can easily investigate the object with:

```ruby
e.describe
# Prints something like ....
```

All entity properties are available through methods:

```ruby
e.capital

e.capital.describe

# ...and so on
e.capital.head_of_government.describe
```

**Next**: more about [[Entity]] and its properties.
