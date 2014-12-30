###List of all keywords

To get list of all keyword from the library put asterisk '*' at the beginning of a line and run keyword completion `Ctrl-Tab`.

***

###Amplitude datalines format

With the plugin you can in easy way change number format as you like.

For details check the [documentation](https://github.com/gradzikb/vim-abaqus/blob/master/doc/abaqus.txt).
`:help abaqus-numberFormat`

![vimAbaqusAmpCmdNumberFormat](https://raw.github.com/wiki/gradzikb/vim-abaqus/gifs/vimAbaqusAmpCmdNumberFormat_2x.gif)

***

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

###Abaqus Definition

`[Ctrl-d` move you to Abaqus definition (nset/elset/surface/material/...) for name under the cursor. 

***