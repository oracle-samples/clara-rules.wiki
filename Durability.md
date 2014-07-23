**In progress -- to be included in Clara 0.6.0**

The state of Clara sessions can be obtained as a data structure that can be persisted and reloaded as needed. Clara doesn't define a storage mechanism, but users can safely write session state as an EDN or Fressian structure to arbitrary external storage.

See the [clara.rules.durability](http://www.toomuchcode.org/clara-rules/doc/clara.rules.durability.html) namespace for details.