To show how you can use VIM and Abaqus together lets do some simple example.

####Model introduction
The model includes two rigid bodies (punch & supports) and one deformable body (pipe).
The supports are fixed in space and the punch will be moved down to perform 3 point bending of the pipe.

![vimAbaqus_mesh](https://raw.githubusercontent.com/wiki/gradzikb/vim-abaqus/jpegs/3p_bending_mesh.jpg)

####Workflow
Steps to perform the example analysis are:
- get a mesh from any pre-processor you like, we can do a lot things in VIM but not meshing ;-)
- setup model in VIM, [see here](http://youtu.be/cQ0ItTGFwLs)
- submit the analysis
- see results

####Results
Stress distribution:

![vimAbaqus_mesh](https://raw.githubusercontent.com/wiki/gradzikb/vim-abaqus/jpegs/3p_bending_stress.jpg)