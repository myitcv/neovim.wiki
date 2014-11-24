## Overview

* Plugin writers `import github.com/myitcv/neovim` into their package. Let's use `github.com/myitcv/neovim/example` as an example of one such package
* A plugin package contains a number of types `P` that implement the `neovim.Plugin` interface. `example.Example` is one such type
* A plugin can define asynchronous and synchronous endpoints
* Any methods defined on `P` with the signature `func(**) (**, error, error)` are defined to be synchronous; `example.GetANumber` is one such example
* Any methods defined on `P` with the signature `func(**) (error)` are defined to be asynchronous
* Any exported types in the plugin's package that do not directly implement `neovim.Plugin` are defined to be asynchronous channel endpoints; `example.BufCreate` is one such example

## TODO

* Finish code generator for user plugins (i.e. the bit that generates `github.com/myitcv/neovim/example/gen_example.go`
* Write generator for plugin manifest (i.e. the bit that generates the call to `remote#host#RegisterPlugin`); this will represents the union of all the plugins compiled into the plugin host
* Tidy up code

## Notes

* Package will move to `github.com/neovim/go/nvim` once more mature