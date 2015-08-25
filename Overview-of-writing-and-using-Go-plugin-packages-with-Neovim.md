# *** THIS IS OUT OF DATE ***

See the [`Example`](https://github.com/myitcv/neovim/tree/master/example) plugin for a brief `README` on how to implement your own Go plugin. This is all still very much work in progress... Once things stabilise this wiki will be updated


***


## `godoc`

See http://godoc.org/github.com/myitcv/neovim

## Overview of the `neovim` package

* All API methods<sup>1</sup> are supported (in fact `neovim` is in large part code generated from the output of `nvim --api-info`)
* Plugins use a `neovim.Client` to communicate with their host Neovim instance
* This client can be used safely from multiple go-routines
* Plugins will be compiled into a single plugin host (see next section)

_<sup>1</sup> with the exception of a couple listed in the [TODO](TODO)_

## Current state of the nation

Two major tasks remain before writing Go plugin packages becomes a reality:

* Code generating wrappers around plugins
* Code generating a plugin host that once compiled will aggregate all plugins you want to have available in Neovim



## Writing a package

1. Go plugins are regular Go packages. Let's use [`github.com/myitcv/neovim/example`](http://godoc.org/github.com/myitcv/neovim/example)([code](https://github.com/myitcv/neovim/blob/master/example/example.go)) as an example of one such package
2. Plugin writers `import github.com/myitcv/neovim` into their package
3. A plugin package contains a number of types `P` that implement the `neovim.Plugin` interface. [`example.Example`](https://github.com/myitcv/neovim/blob/master/example/example.go#L8) is one such type
4. A plugin can define asynchronous and synchronous endpoints
5. Any exported methods defined on `P` with the signature `func(**) (**, error, error)` are defined to be synchronous; [`example.GetANumber`](https://github.com/myitcv/neovim/blob/master/example/example.go#L42) is one such example
6. Any exported methods defined on `P` with the signature `func(**) (error)` are defined to be asynchronous
7. Any exported types in the plugin's package that do not directly implement `neovim.Plugin` are defined to be asynchronous channel endpoints; [`example.BufCreate`](https://github.com/myitcv/neovim/blob/master/example/example.go#L38-L40) is one such example
8. Once these methods and types are defined, the plugin writer uses the provided code generator (not yet complete) to generate MSGPACK decoders, encoders and helper types/functions; the contents of [`gen_example.go`](https://github.com/myitcv/neovim/blob/master/example/gen_example.go) provide an example of the output from this generator step
9. In the `Init` method, the plugin writer registers the sync/async handlers; here we register [`GetANumber`](https://github.com/myitcv/neovim/blob/master/example/example.go#L17) and [`BufCreate`](https://github.com/myitcv/neovim/blob/master/example/example.go#L23)
10. The plugin writer publishes his/her package

Step 9 above needs to be enhanced so that the plugin writer can define how these endpoints get used. This definition would ultimately result in a plugin manifest similar to:

```vim
call remote#host#RegisterPlugin('go', "", [
 \ { 'type': 'function', 'name': 'GetANumber', 'sync': 1, 'opts': {} },
 \ { 'type': 'autocmd', 'name': 'BufCreate', 'sync': 0, 'opts': {} }
 \ ])
```

Details TBC on this part.

## Installing a plugin package

* Plugins will be discovered via some central repository, details currently being worked out in https://github.com/neovim/neovim/issues/247
* A user of a Go plugin must have the Go toolset (`>= 1.3`, to be confirmed) installed
* The user will, as a one off, need to install the very poorly named `neovim-go-plugin-manager` via: `go get github.com/myitcv/neovim/cmd/neovim-go-plugin-manager`
* Once the plugin manager is installed, new plugins can be installed via `neovim-go-plugin-manager github.com/myitcv/neovim/example`
* This step generates and compiles a plugin host from the list of installed plugins as well as a single manifest that represents the union of all the plugin manifests

## Getting up and running

The following instructions will enable you to use the very boring `github.com/myitcv/neovim/example` plugin

* Ensure you have Go `>= 1.3` 
* Build Neovim from the `go-plugin-support` branch of `git@github.com:myitcv/neovim-editor.git`
* Ensure `nvim` is on your path
* ... then:

```bash
mkdir -p $HOME/.nvim/rplugin/go
go get github.com/myitcv/neovim/cmd/neovim-go-plugin-manager
$GOPATH/bin/neovim-go-plugin-manager github.com/myitcv/neovim/example
```

Add the following to the bottom of your `.nvimrc` (the plugin binding (not yet complete), in conjunction with `:UpdateRemotePlugins` will, in time, manage this step for you):

```vim
call remote#host#RegisterPlugin('go', "", [
 \ { 'type': 'function', 'name': 'GetANumber', 'sync': 1, 'opts': {} },
 \ { 'type': 'autocmd', 'name': 'BufCreate', 'sync': 0, 'opts': {} }
 \ ])
```

Now launch `nvim`. Observe the logging to `/tmp/neovim_go_plugin_host`. And also try and execute `:echo GetANumber()`

## TODO

* Finish code generator for user plugins (i.e. the bit that generates `github.com/myitcv/neovim/example/gen_example.go`
* Write generator for plugin manifest (i.e. the bit that generates the call to `remote#host#RegisterPlugin` see above); this will represent the union of all the plugins compiled into the plugin host
* Finish `neovim-go-plugin-manager`; lots of work needed here
* Tidy up ALL code, `go vet` etc

## Questions

* How to order (or otherwise) async notifications; at the moment even if the notifications are produced in order, there is no guarantee they will be received in order

## Notes

* Package will move to `github.com/neovim/go/nvim` once more mature
* At present extra tooling is required to use Go plugins, to recompile the plugin host; this may not always be the case but is the most practical solution for now
* As Go plugins are simply Go packages, a plugin repository (or similar) need only give the location of the package, e.g. `github.com/myitcv/neovim/example`