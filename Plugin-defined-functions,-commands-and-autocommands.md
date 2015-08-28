Some rough notes on how the Neovim defined concepts of functions, commands and autocommands map to Go plugin specifications.

### Functions

* Function names must be alphanumeric and start with a capital letter (`:help E124`)
* Functions may take arguments (`:help function-argument`)
* Functions may optionally be defined to be range-based (`:help func-range`) - _waiting on [#3259](https://github.com/neovim/neovim/pull/3259) for this to be supported_
* Neovim extends the definition to optionally include an `eval` value ([code reference](https://github.com/neovim/neovim/blob/82296510879d6e18036ba45447d348bba41be52e/runtime/autoload/remote/define.vim#L160))