Setting up your development environment is quite easy. For the moment, lets assume that you use Eclipse, but without the eGit plugin.

* Lets begin with a checkout of the project: `git clone https://github.com/jeromewagener/Sammelbox.git`
* Start Eclipse, create a new workspace, and go to the "File menu" and select "Import..."
* Inside the "Import" dialog select "Existing Projects into Workspace"
* Eclipse should recognize the project at this point. If not, browse to the directory which contains the .project and .classpath files. In both cases, click "OK" to proceed
* Click "Finish" and you're done. **DO NOT check the "copy projects into workspace checkbox!**
* Finally you need to adapt your BuildPath. The version you checked out will contain a placeholder named SWT-XXX which must be replaced by the SWT version for your operating system.
* You can now work with the codebase :-)
