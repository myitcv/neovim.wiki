## Acme-esque `/mnt/acme` access to buffers

* Maintain a virtual file system of open buffers
* Expose to other plugins - will need to ensure that the Neovim process is in a separate process namespace to avoid clashes
* Like `/mnt/acme`
* Offsets exposed via address are line and character offsets? 

## Shell interaction

* Is there anything like this for Vim?
* Use acme `win` command as a model
* Output point is the point after which input is considered 
* Enter transfers text after output point to `stdin` of shell
* `stdout` of shell is placed after output point
* Pressing enter or printing `stdout` advances output point
* If the output point is deleted, recreate as last line
* Can insert text anywhere 
* Per [Russ cox video on acme](https://www.youtube.com/watch?v=dP1xVpMPn8M)
* Jump to last line would take you to last character if no command entered
* Could execute by reference to vim line number
* Middle click executes selection in this context
* Scroll down to show output with some space if possible
* Cannot enter insert mode around prompt - how does acme enforce this?
* Unsure what should happen if you try and `O` on last line (execute current line)? Or enter is command that sends to stdin