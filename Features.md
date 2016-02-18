## Working with single Reality entity

```ruby
# when you know what you want:
Reality.city('Berlin')        # => #<Reality::City(Berlin)>
Reality.city('Harry Potter')  # => nil

# when you want just an entity of whatever type it would be:
Reality.entity('Berlin')        # => #<Reality::City(Berlin)>
Reality.entity('Harry Potter')  # => #<Reality::Entity(Harry Potter)>

# when you know there would be some confusion:
Reality.variants('Harry Potter')
# #=> ....
```

### Entity fields and associations

There's several types of data entity can contain.
For example:

```ruby
c = Reality.country('Argentina')
c.long_name # => just string
c.area # => #<Reality::Measure()>
c.coord # => #<Reality::Geo::Coord()>
```

One of very frequent and most useful examples is link to other entity:

```ruby
c.capital
c.continent
c.currency
```

Initially, all of it are just some _entities_, but you can try to use
it by explicitly calling `load!` or implicitly trying to call methods:

```ruby
c.capital # => Reality::Entity
c.capital.load! # => Reality::City
c.capital.area # =>

c.continent # => Reality::Entity
c.continent.area # =>
c.continent # => Reality::Continent
```

FIXME: "proposed entity type"?..

What entity types Reality is aware about and can provide properties?

### Default properties

There are some properties `Reality` can parse for _any_ entity, if they
are existing in Wikipedia or Wikidata:

```ruby
e = Reality.entity('Assassination of John F. Kennedy')
#
# note that it's entity of "generic" type
e.coord # =>
e.time # =>
e.description
```

## Working with lists of entities

```ruby
# All countries of the world (Warn: it's like 2-5 min of data loading,
# depending on your internet connection!):
Reality.countries.to_a # => list of ...

# Without full data loading, just list of entities:
Reality.countries(load: false).to_a

# Filter list before loading:
Reality.countries.where(continent: 'Africa').to_a
Reality.countries.where(population: 10_000..1_000_000)
```

About lists accuracy:

List associations:

## Search for entities

## Introspection and investigation

## On data accuracy
