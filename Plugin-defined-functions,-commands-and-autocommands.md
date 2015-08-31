# &#42;WIP&#42;

Some rough notes on how the Neovim defined concepts of functions, commands and autocommands map to Go plugin specifications.

Here is a table of the options that are supported by remote function, command or autocommand definitions:

Option|Function|Command|Autocommand
------|--------|-------|-----------
[Range](http://neovim.io/doc/user/eval.html#:func-range)|Y|Y|&nbsp;
[Bang](http://neovim.io/doc/user/map.html#:command-bang)|&nbsp;|Y|&nbsp;
[`eval`](https://github.com/neovim/neovim/blob/82296510879d6e18036ba45447d348bba41be52e/runtime/autoload/remote/define.vim#L240-L248)|Y|Y|Y
[Pattern](http://neovim.io/doc/user/autocmd.html#autocmd-patterns)|&nbsp;|&nbsp;|Y
Complete|&nbsp;|Y|&nbsp;
`n-args`|&nbsp;|Y|&nbsp;
Count|&nbsp;|Y|&nbsp;
Register|&nbsp;|Y|&nbsp;

### Functions

* Function names must be alphanumeric and start with a capital letter (`:help E124`)
* Functions may take arguments (`:help function-argument`)
* Functions may optionally be defined to be range-based (`:help func-range`) - _waiting on [#3259](https://github.com/neovim/neovim/pull/3259) for this to be supported_
* Neovim extends the definition to optionally include an `eval` value ([code reference](https://github.com/neovim/neovim/blob/82296510879d6e18036ba45447d348bba41be52e/runtime/autoload/remote/define.vim#L160))

### Commands

Notes on commands here

* Neovim extends the definition to optionally include an `eval` value ([code reference](https://github.com/neovim/neovim/blob/82296510879d6e18036ba45447d348bba41be52e/runtime/autoload/remote/define.vim#L160))


### Autocommands

Notes on autocommands go here

* Neovim extends the definition to optionally include an `eval` value ([code reference](https://github.com/neovim/neovim/blob/82296510879d6e18036ba45447d348bba41be52e/runtime/autoload/remote/define.vim#L160))

### Option: Range, Bang and `eval`

Options Range, Bang and `eval` influence the arguments sent by Neovim to `rpcrequest`/`rpcnotify`. This therefore requires corresponding MSGPACK handlers on the Go plugin side.

The [`rpcrequest`/`rpcnotify` call](https://github.com/neovim/neovim/blob/82296510879d6e18036ba45447d348bba41be52e/runtime/autoload/remote/define.vim#L159) for a function effectively has the following arguments (using array notation):

```
channel, method, functionArgs, ?range, ?eval
```

`functionArgs` is an array of values of arbitrary type (but types known to the plugin author)

If range is specified (for either functions or commands) then its type structure is known:

```
[int64, int64]
```

An `eval` result can be an arbitrary type, but it will be know to the plugin author (the author of the `eval` string). We need to support this.

Taking a complete example, the following specification for functions is proposed (this naturally extends to commands which also support Range and `eval` options, and autocommands which also support `eval`):

```go
// our plugin type Example implements neovim.Plugin
type Example struct {
  ...
}

...

//neovim:evalopt
func (e *Example) DoSomething(o *neovim.MethodOptionParams, s string, i int, er MyEvalResult) (int, error, error) {
  // This method is:
  //
  // * synchronous by virtue of (..., error, error) return type
  // * accepts two parameters, a string and integer
  // * expects an `eval` result
  // * returns an integer
  ...
}

// EvalResult implements msgp.Decodable
type EvalResult struct {
  S []byte // this will become string once https://github.com/neovim/neovim/issues/1250 is resolved
  I int
}
```

The registration of this function complements the definition:

```go
// newDoSomethingSyncResponder is code generated (see https://github.com/myitcv/neovim/issues/24)
func (n *Example) Init(c *neovim.Client, l neovim.Logger) error {
  c.RegisterSyncFunction("DoSomethingSync", n.newDoSomethingSyncResponder, true, true)
  ...
}
```

Points to note:

* All types are supported for plugin method parameters and return values as long as they support `msgp.Decodable`
* The `eval` option is indicated by a `//neovim:evalresult` directive associated with a plugin method; this must be matched by a registration with the `eval` parameter set to `true` (is there a way to make this more robust?)

### 'Complex' values in Neovim

Via the use of [`msgp`'s tuple directive](https://github.com/tinylib/msgp/wiki/Preprocessor-Directives#tuple), mixed arrays in Neovim can be translated into Go structs. 

Taking the example of `MyEvalResult` from earlier, a Neovim array:

```
[string, int]
```

can be encoded/decoded to/from a `MyEvalResult` instance.

So the following would be a valid `eval` option given the above plugin method specification:

```
{'eval': "['42',42]"}
```

With this specification the [code generation tool mentioned in #24](https://github.com/myitcv/neovim/issues/24) would be able to automatically define an appropriate wrapper.