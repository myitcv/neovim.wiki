* Add a method GetPlugin that takes a `reflect.Type` and returns an instance of the plugin of that type once it has initialised
* We could extend this by adding  dependency loop detection via parsing
* Nothing wrong with creating another instance of a plugin and calling init just wasteful

