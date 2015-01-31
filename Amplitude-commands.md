###Amplitude commands

The plugin gives you commands to work with *AMPLITUDE data lines.
The commands let you do basic operations like scaling & shifting
or more complicated operations like resampling.

####List of commands
- AbaqusScale    - scale x and/or y data
- AbaqusShift    - shift x and/or y data
- AbaqusAddPoint - add new point
- AbaqusResample - resample amplitude
- AbaqusSwap     - swap x and y columns

###User guide
For more information please take a look into chapter 7 of [plugin documentation](https://github.com/gradzikb/vim-abaqus/blob/master/doc/abaqus.txt)

`:help abaqus-ampCommands`

###Examples

![vimAbaqusAmpCmdScaleShift](https://raw.githubusercontent.com//wiki/gradzikb/vim-abaqus/gifs/vimAbaqusAmpCmdScaleShift_2x.gif)

![vimAbaqusAmpCmdResample](https://raw.githubusercontent.com/wiki/gradzikb/vim-abaqus/gifs/vimAbaqusAmpCmdResample_2x.gif)

![vimAbaqusAmpCmdAddPoint](https://raw.githubusercontent.com/wiki/gradzikb/vim-abaqus/gifs/vimAbaqusAmpCmdAddPoint_2x.gif)

###Datalines number format
Amplitude commands has one nice hidden option. They can control format of all numbers in the amplitude.
For details check the [documentation](https://github.com/gradzikb/vim-abaqus/blob/master/doc/abaqus.txt).

`:help abaqus-numberFormat`

![vimAbaqusAmpCmdNumberFormat](https://raw.github.com/wiki/gradzikb/vim-abaqus/gifs/vimAbaqusAmpCmdNumberFormat_2x.gif)