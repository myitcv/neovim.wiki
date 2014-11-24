## Overview

* Go plugins are regular Go package. Let's use [`github.com/myitcv/neovim/example`](http://godoc.org/github.com/myitcv/neovim/example)([code](https://github.com/myitcv/neovim/blob/master/example/example.go)) as an example of one such package
* Plugin writers `import github.com/myitcv/neovim` into their package
* A plugin package contains a number of types `P` that implement the `neovim.Plugin` interface. [`example.Example`](https://github.com/myitcv/neovim/blob/master/example/example.go#L8) is one such type
* A plugin can define asynchronous and synchronous endpoints
* Any methods defined on `P` with the signature `func(**) (**, error, error)` are defined to be synchronous; [`example.GetANumber`](https://github.com/myitcv/neovim/blob/master/example/example.go#L42) is one such example
* Any methods defined on `P` with the signature `func(**) (error)` are defined to be asynchronous
* Any exported types in the plugin's package that do not directly implement `neovim.Plugin` are defined to be asynchronous channel endpoints; [`example.BufCreate`](https://github.com/myitcv/neovim/blob/master/example/example.go#L38-L40) is one such example
* Once these methods and types are defined, the plugin writer uses the provided code generator (not yet complete) to generate MSGPACK decoders, encoders and helper types/functions; the contents of [`gen_example.go`](https://github.com/myitcv/neovim/blob/master/example/gen_example.go) provide an example of the output from this generator step
* In the `Init` method, the plugin writer registers the sync/async handlers; here we register [`GetANumber`](https://github.com/myitcv/neovim/blob/master/example/example.go#L17) and [`BufCreate`](https://github.com/myitcv/neovim/blob/master/example/example.go#L23)
* The plugin writer publishes his/her package

## TODO

* Finish code generator for user plugins (i.e. the bit that generates `github.com/myitcv/neovim/example/gen_example.go`
* Write generator for plugin manifest (i.e. the bit that generates the call to `remote#host#RegisterPlugin`); this will represents the union of all the plugins compiled into the plugin host
* Tidy up code

## Notes

* Package will move to `github.com/neovim/go/nvim` once more mature