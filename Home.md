Welcome to the reality wiki!

First, very hilevel, idea/featurelist:
* easy extract any real world "entity" or list of entities;
* all entities are connected;
* real world categories are integrated (geography, time, measurement units);
* everything is inspectable and navigable on-the-fly.

First, unstructured and raugh, showcase of what Reality will once be:
```ruby
Reality.city('Los Angeles').population
Reality.cities.sample(20)
Reality.city('Kharkiv').street('Pobedy ave').addresses # via OpenStreetMap
Reality.city('London').time

Reality.country('Ukraine').prime_minister.birthday.weekday
Reality.countries.select{|c| c.languages.include?('German')}
# or:
Reality.countries.where(languages: 'German')

Reality.group('Muse').albums.last

Reality.building('Eiffel Tower').geo_position

Reality.entity('Quantico') # => Reality::Disambiguation[], as per https://en.wikipedia.org/wiki/Quantico

Reality.word('fuck').translate('ru') # => via Wiktionary

Reality.person('Van Gogh').works.first(20).map(&:image) # => array of RMagick::Image

# Everything is connected!
Reality.person('Mahatma Gandhi').birthplace.
  route_to(Reality.person('Adolf Hitler').birthplace).
  cities.map(&:current_weather)

# geo:
include Reality
Geo.here # via IP databases or some more complicated stuff
Geo.at('Pnom-Penh, Cambodia').sunset

# measures:
Reality.city('Kharkiv').area.to('km2')
Reality::Measure(1, 'oz').to('g') # also optional refinement 1.oz.to_g

# meta
Reality.aspects # list of all you can query
Reality.check!  # can't stand without this method name! will check connectivity and libraries availability, 
                # and actual keys for servers requiring keys (like OpenExchange) and so on
```
Feel free to extend this showcase with tons of cool ideas!