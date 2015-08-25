
Critical path items include:

1. Finalise the specification of how plugins will be written ([#23](https://github.com/myitcv/neovim/issues/23))
2. Write a tool that takes a plugin definition (from step 1) and code generates the necessary type and MSGPACK wrappers ([#24](https://github.com/myitcv/neovim/issues/24))
3. Ensure that the tool from step 2 also generates test skeletons ([#24](https://github.com/myitcv/neovim/issues/24))
4. Defining the concept of a plugin host for Go plugins (partially captured in [#10](https://github.com/myitcv/neovim/issues/10))
  * Probably start basic with a plugin host representing the compiled combination of `n` plugin packages
  * Do these plugin packages need to be namespaced (or equivalent) in some way?
5. Define how the Go plugin host will interact with Neovim (partially captured in [#10](https://github.com/myitcv/neovim/issues/10))
  * Refer as a starting point to the [Python provider](https://github.com/neovim/neovim/blob/master/runtime/autoload/provider/python.vim)

Other items, less critical path but no less important:

* Tidy up codebase
  * There will be significant overlap between the code generation of the API and the code generation of the wrappers around plugins (because both are concerned with the mapping of API types `<->` MSGPACK types `<->` Go types
  * Define how error handling will work
  * Implement error handling (currently the plugin host just explodes)
* Right now we assume `&encoding=utf-8`. As the discussion in [#1250](https://github.com/neovim/neovim/issues/1250) concludes we should either support the different values for `&encoding` or settle on assuming the Neovim API is specified in terms of `utf-8` strings. [This comment](https://github.com/neovim/neovim/issues/1250#issuecomment-134080931) suggests a way forward. Captured in [#11](https://github.com/myitcv/neovim/issues/11)
