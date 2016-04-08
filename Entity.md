## Loaded and not loaded entities. Implicit loading

When you create a Reality::Entity like this:

```ruby
argentina = Entity('Argentina')
```

it is already _loaded_ (all relevant Wikipedia/Wikidata information is
fetched and parsed). But related entities are not:

```ruby
argentina = Entity('Argentina')
# => #<Reality::Entity(Argentina):country>

argentina.loaded?
# => true

argentina.capital
# => #<Reality::Entity?(Buenos Aires)>
# ^ note the question mark in entity inspect

argentina.capital.loaded?
# => false
```

That means, the entity needs to be loaded before you can use some of
its properties:

```ruby
argentina.capital.load!
# ...will take some seconds, depending on size of data and your connection
argentina.capital.loaded?
# => true

argentina.capital.area
# => #<Reality::Measure(203 km²)>
```

Also, all entities are loaded implicitly on method missing, so you, in
fact, can just do:

```ruby
argentina = Entity('Argentina')
argentina.capital.area # this will take some time
# => #<Reality::Measure(203 km²)>
argentina.capital.loaded?
# => true
argentina.capital.population # now, this will be instant
# => #<Reality::Measure(2,890,151 person)>
```

You can also create entities in "not loaded" state, it is helpful sometimes:
```ruby
argentina = Entity.new('Argentina')
# => #<Reality::Entity?(Argentina)>
argentina.loaded?
# => false
```

## What data is available for entity and where it comes from

## Secondary types for entities

## Entity names

**Next**: entity [[List]]s
