**Sorry, the Wiki is undewritten and outdated as of now. Pleaser refer
to [README](https://github.com/molybdenum-99/reality) and wait until
we'll have time to do some cleanup here...***


**Reality** provides you with easy access to knowledge about world, taken
from Wikipedia, Wikidata, OpenStreetMap and (in the future) many other
sources.

But lets look at the code

```ruby
tower = Reality.entity('Eiffel Tower')
# => 
tower.properties
# =>

# each property can be called as a method:
tower.height
# =>
tower.coord
# =>
tower.country
# =>

tower.description
# => 
```

You may note to this point that many properties are special types, taylored
for pretty printing and usability:

```ruby
# Reality::Measure - measurements with units
tower.height.units
# =>
tower.height.amount
# =>
tower.height / Reality::Measure(3, 'floor')
# =>

# Reality::Geo::Coord - simple useful (lat, lng) type
tower.coord.latlng
tower.coord.links

tower.coord.distance_to(Reality.entity('Taj Mahal'))
# =>
tower.coord.distance_to(Reality.entity('Taj Mahal')) / tower.height
# => 

# Several services are mashed into Coord, try this:
tower.coord.weather # via OpenWeatherMap
# =>
tower.coord.timezone # via GeoNames
# => 
```

Now look at this:
```ruby
tower.country
# => #<Reality::Entity?(France)>

# Question mark means not loaded entity. You can:
tower.country.load!
# => #<Reality::Entity(France):country>

# and now
tower.country
# => #<Reality::Entity(France):country>

tower.country.area
# => ...
tower.country.gdp
# =>
tower.country.capital
# =>

# Look, Ma! Next level!
tower.country.capital.population
# => 
# Entities are loaded implicitly by method_missing
```

## Entity types

You may note now that France and Paris seem to have special "tags"
(`:country` and `:city`). That's because for several classes of most
popular data (like cities and countries and continents and planets and
more to come) Reality not only extracts Wikidata data and Wikipedia
abstract, but also parses Wikipedia pages to extract data not available
in Wikidata (like city area and population for most cities).

Moreover, those entities-on-steroids provide additional methods for further
investigations:
```ruby
france = tower.country
france.cities
# => ..........
```
NB: List of cities fetched in separate request, so it would not be
present in `france#to_h`

## Entity lists

Whenever you see _array of entities_ returned by some entity method,
it's not just array, but EntityList instance. One huge advantage of
EntityList -- it's able of _batch loading_ of its contents. Like this:

```ruby
france.neighbours
# => 
france.neighbours.load!
# =>
france.neighbours.map(&:area)
# =>
```

Reality also comes with few handy lists, like:
```ruby
Reality.countries
# =>
```
Note though, that even batch-loading of this list takes ~2 min on good
internet. Though, if you need less countries, you can do things like:
```ruby
Reality.entity('Europe').countries
# => 
```

More to come! :)

## On data quality

Reality data quantity and quality depends on
