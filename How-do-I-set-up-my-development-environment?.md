Setting up your development environment is quite easy. For the moment, lets assume that you use Eclipse.

* Create a new folder for your developments: e.g. 

`mkdir Sammelbox`

* Begin with a checkout of the project from within the previously created folder:
 
`cd Sammelbox`

`git clone https://github.com/jeromewagener/collector-desktop.git`

* Start up Eclipse, and create your workspace inside the previously created folder
** Create a new empty project. _(You can also name it Sammelbox)_
** Right click onto the empty project and click "Import...". Then goto General -> File System
** Browse to the sub-folder which contains the source folders _(src, res, lib, ...)_
** Check all folders to be imported
** Click the ADVANCED button and select "Create links in workspace" as well as "Create virtual folders"
** Click Finish
** Now you just need to adapt your BuildPath. From the lib folder select the SWT library for your platform as well as all other libaries.
** Depending on your configuration, it might be necessary to run the main target of the ant build.xml file

*Finished* 

