Setting up your development environment is quite easy. For the moment, lets assume that you use Eclipse, but without the eGit plugin.

* Create a new folder for your developments: `mkdir Sammelbox`

* Begin with a checkout of the project from within the previously created folder: 

`cd Sammelbox` `git clone https://github.com/jeromewagener/collector-desktop.git`

* Start up Eclipse, and create your workspace inside the previously created folder
    * Create a new empty Java project. _(You can also name it Sammelbox)_
    * Right click onto the empty project and click "Import...". Then goto General -> File System
    * Browse to the sub-folder which contains the source folders _(src, res, lib, ...)_
    * Check all folders to be imported
    * Click the **Advanced** button and select the "Create links in workspace" as well as "Create virtual folders" checkboxes 
    * Click Finish
    * Now you just need to adapt your BuildPath. From the lib folder select the SWT library for your platform as well as all the other libraries in the folder. 
    * In some cases it might be necessary to include the 'res' folder as source folder such that it is exported into the jar. Otherwise essential resources will be missing. _(Only necessary if you don't use the ant file to build)_
    * Depending on your configuration, it might be necessary to run the main target of the ANT build.xml file first

All code that is now modified through Eclipse is automatically stored in the separate code folder. If you performed the git clone from above, then the code folder is inside collector-desktop. If you want to commit a change, you can just use `git commit -m "my message"` to commit to your local repository as well as `git push origin master --force` to push it to the origin.

