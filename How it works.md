For any entity (or list of entities) you request, it will do:
* query English Wikipedia for this entity by name;
* gather data from Wikipedia **and** Wikidata, by several parsing rules
  (the list of them is growing every day);
* present you with `Entity` object with ton of useful methods.

Above this core functionality, **Reality** also does:
* allow you to navigate through entity and linked entities and lists of
  them;
* provide some (simple, but pretty looking) value classes like "amount
  with units" (see distances and populations above), "geo coordinates",
  "timezone offset" and so on;
* mix some other services (few for now, dozens in future) into those
  value types, like `Geo::Coord#weather` through OpenWeatherMap and
  so on.

Eventually, **Reality**, following its pretentious name, plans to interconnect
multiple open data sources (all of them!) into easily navigable and usable
graph of Ruby objects. Or something like that.
