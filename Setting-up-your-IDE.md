***

### Setting up Eclipse

If you haven’t cloned the project yet, clone it now using the following command:
> git clone https://github.com/jeromewagener/Sammelbox.git

After the project has been cloned, change into the Sammelbox-Desktop folder and run the corresponding Maven command:
`cd Sammelbox-Desktop`
`mvn eclipse:eclipse`

This command will download all required dependencies and generate all project files needed by Eclipse. Afterwards, you can import the project as a standard Eclipse project. However, depending on your Eclipse environment, the following error messages might appear in the error log after importing:
> Unbound classpath variable: 'M2_REPO/...' in project 'Sammelbox-Desktop' ...

In this case, it is necessary to define a classpath variable that points to your local Maven repository.
Use Properties >> Java Build Path >> Libraries >> Add Variable... *(Button)* >> Configure Variables... *(Button)* >> New... *(Button)* to define a new variable named **M2_REPO** which points to your local repository!

Your local Maven repository is normally located under:
* **Linux** `~/.m2/repository`
* **Windows** `C:\Documents and Settings\${your-username}\.m2\repository` or `C:\Users\${your-username}\.m2\repository`

A handy feature while developing is seeing changes from within eclipse using the egit plugin: 

> If you are using git from an external tool or the commandline, you can review your local changes from within eclipse.

If it is not installed you can easily install it using the marketplace. Then turning on the quick-diff feature highlights all local changes since the last commit. This feature can be found under: Preferences >> Editors >> Text editors >> Quick-diff. Enable quick-diff (Show differences in the overview ruler highlights changes the same as warnings and errors next to the scrollbar). Finally set the reference source to 'A git revision'.

If you can't see any changes, you might have forgotten to import the git folder. When importing the project import the root folder you cloned e.g Sammelbox that includes the Sammelbox-Desktop folder with the Java project and the git folder. Don't forget then to check the option 'Search for nested projects'


***

### Setting up IntelliJ

TODO

***

### Setting up Netbeans

TODO

***
