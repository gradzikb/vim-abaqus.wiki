The plugin is configured to help you work with abaqus include files and VIM.

###File names completion

If you work with many includes file you can use `Ctrl-x Ctrl-f` for VIM file names completion feature

![vimAbaqusFileCompletion](https://raw.github.com/wiki/gradzikb/vim-abaqus/gifs/vimAbaqusFileCompletion_2x.gif)

***

###Jump to include file

The plugin supports *INCLUDE syntax to work with include files.
Just put cursor at line with *INCLUDE and use VIM 
`gf` command to open include file in current window or `gF` to open include file in new window.

***
###Include files check

You can use VIM `:checkpath` command to see if all your include paths are valid before you submit the analysis. 

***
