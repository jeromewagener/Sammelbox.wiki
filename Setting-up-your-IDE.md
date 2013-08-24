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

***

### Setting up IntelliJ

TODO

***

### Setting up Netbeans

TODO

***
