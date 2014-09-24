* Overview of neovim editor
* Overview of plugin architecture
* Go client package 
* Go plugin architecture
  * package based
  * compiled
  * getting hold of other instances
* Plugin manager
  * install
  * remove
  * template
* Demo write a plugin
  * template
  * watcher to run tests (unless neogo has surpassed this)

Go packages needn't provide plugins - could simply provide utility. Eg something that takes a buffer watches it and exposes a channel of something. Good example would be the AST generator. This would then pipe into the syntax generator. But the tag bar plugin could lean on this too. 

Leads into what is / isn't a plugin. Eg AST example is not. A plugin exposes methods that can be called or hooks into events. 

Hence only export what you want to be used by other plugins

Note on daemon tools and plugin adapters, Eg `gocode`
