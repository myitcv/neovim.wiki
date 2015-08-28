# &#42;WIP&#42;

Some rough notes on how the Neovim defined concepts of functions, commands and autocommands map to Go plugin specifications.

Here is a table of the options that are supported by remote function, command or autocommand definitions:

Option|Function|Command|Autocommand
------|--------|-------|-----------
Range|Y|Y|&nbsp;
Bang|&nbsp;|Y|&nbsp;
`eval`|Y|Y|Y
Pattern|&nbsp;|&nbsp;|Y
Complete|&nbsp;|Y|&nbsp;
`n-args`|&nbsp;|Y|&nbsp;
Count|&nbsp;|Y|&nbsp;
Register|&nbsp;|Y|&nbsp;

### Functions

* Function names must be alphanumeric and start with a capital letter (`:help E124`)
* Functions may take arguments (`:help function-argument`)
* Functions may optionally be defined to be range-based (`:help func-range`) - _waiting on [#3259](https://github.com/neovim/neovim/pull/3259) for this to be supported_
* Neovim extends the definition to optionally include an `eval` value ([code reference](https://github.com/neovim/neovim/blob/82296510879d6e18036ba45447d348bba41be52e/runtime/autoload/remote/define.vim#L160))

This means the [`rpcrequest`/`rpcnotify` call](https://github.com/neovim/neovim/blob/82296510879d6e18036ba45447d348bba41be52e/runtime/autoload/remote/define.vim#L159) effectively has the following arguments (using array notation):

```
[channel, method, functionArgs, ?range, ?evalResult]
```

### Option: Range

If range is specified (for either functions or commands) then its type structure is known (using Go types):

```
[int64, int64]
```

### Option: `eval`

An `eval` result can be an arbitrary type. But it will be know to the plugin author. 

Taking a complete example, the following specification for functions is proposed