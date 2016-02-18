Showcasing is **primary** target of Reality.

All countries in the world:

Their francaise names:

...or marathi names, maybe?..

Argentinian cities...

with their mayors:

Or look at this: sort all European countries by GDP?

Too rough? Lets use some WorldBank indicators, very precise:

Too boring? How about this: sll GitHub stargazers for popular repository,
their current time and weather:

Geography is boring also?

How about movies?

You don't like us earthlings at all?.. So, look at planets:

...or, if you are a fan of deep space, look at ALL planets:

========================================================================
## Receive some data for a list of objects


```ruby
Reality.cities('Berlin', 'London', 'Buenos-Aires').
  map{|city| city.coord.weather.temperature}

Reality.cities('Berlin', 'London', 'Buenos-Aires', 'It is not existing').
  to_h{}
```

Rich data samples for experiments:


Extracting context of existing data: (country by city)
Enrichment of existing data: (weather in city)
Stats for moderate amounts of well-known data: (gdp by countries)
