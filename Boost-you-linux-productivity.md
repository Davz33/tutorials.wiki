# Shell handling
## Speed and multi-tasking
### Tmux
* New tmux session: `tmux new -s <name>`  
* Lis sessions: `tmux ls`  
* Split panes horizontally: press `Ctrl+b`, press `%`  
* Split panes vertically: press `Ctrl+b`, press `"`  
* Move to pane: press `Ctrl+b`, then navigate with arrow keys
* Kill current pane: press `Ctrl+b`, press `x`, press `y`  
* Enable mouse mode  
* With this, you'll be able to resize panel by sliding your cursor  
* `touch ~/.tmux.conf && echo "set -g mouse on" >> ~/.tmux.conf && tmux source-file ~/.tmux.conf` 
  * note: once mouse mode has been set, you need to keep `Shift` pressed every time you select and copy a text
***
