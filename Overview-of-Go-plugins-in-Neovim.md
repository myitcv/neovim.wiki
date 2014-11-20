These are (very) rough alpha notes. They will change, as will the implementation they seek to describe.

## Overview

Describing the new plugin architecture of Neovim is beyond the scope of these notes; [the help topic](https://github.com/neovim/neovim/blob/master/runtime/doc/external_plugin.txt) gives a good overview. 

The method of writing Go plugins discussed here follows the plugin host approach (in theory however there is nothing to stop a plugin writer following the plugin-per-process model; we don't discuss that approach here). Go plugin authors will write packages that contain exported types that implement `github.com/myitcv/neovim.Plugin`. Multiple plugins will be code generated into a single plugin host and it is this plugin host that is loaded via `rpcstart`

## Detail on plugin implementation

For this section we use [`github.com/myitcv/neovim/example`](https://github.com/myitcv/neovim/tree/master/example) as our example. This is a standard Go package, as can be seen [from the godocs](http://godoc.org/github.com/myitcv/neovim/example). 

`example` exports the single plugin type `example.Example` which implements [`neovim.Plugin`](http://godoc.org/github.com/myitcv/neovim#Plugin).

`Example` (the plugin type) defines `*Example.GetANumber`, a synchronous method. It is synchronous by virtue of the return type: `(int, error, error)`. An asynchronous method would, by contrast, have the return type `error`. 

`example` (the package) also defines the type `BufCreate` which has a single field of type `int`. Any exported type not implementing `neovim.Plugin` directly is considered to be an indication that a channel-based async handler should be created.

'An indication to what?' I hear. 

If you look at lines [19](https://github.com/myitcv/neovim/blob/master/example/example.go#L19) and [25](https://github.com/myitcv/neovim/blob/master/example/example.go#L25) from `example.go`, you will notice calls to two methods not defined in `example.go`. These methods are defined in `gen_example.go`. `gen_example.go` is the result of running the (as yet incomplete) `neovim-plugin-code-generator` (name will change, don't worry). This tool scans a plugin package and generates code according to the following rules:

* Exported struct types that do not directly implement `neovim.Plugin` are code generated to support asynchronous notification via channel of that type. See [`newBufCreateSub`](https://github.com/myitcv/neovim/blob/master/example/gen_example.go#L9)
* Exported methods on the plugin type, (`example.Example` in this case), are code generated to either `neovim.AsyncDecoder` or `neovim.SyncDecoder`s that call that method according to the return type. A return type of `error` will generate both; `(**, error, error)` will generate only a `neovim.SyncDecoder`

## The missing piece in the puzzle


----------

Go there will be one plugin per host.... but this will be the compiled result of a number of Go plugins
The host will be hosted in user space
The plugins compiled into it
Not sure how we'll generate the manifest for now... but could be something init() related... or running the plugin host in a special mode
