The following page describes how to build Sammelbox using Maven. If you don't have Maven installed yet, you can download it from [maven.apache.org](http://maven.apache.org/). If you are using Ubuntu Linux, execute **sudo apt-get install maven** to automatically install it.

If you haven’t cloned the project yet, clone it now using the following command:
> git clone https://github.com/jeromewagener/Sammelbox.git

After the project has been cloned, change into the Sammelbox-Desktop folder and run the standard Maven build command:
`cd Sammelbox-Desktop`
`mvn clean install`

A new target folder will be created by Maven. Inside this folder, an executable jar file can be found. That's it :-)


***

### Using SonarQube

If you want to use SonarQube in combination with Maven *(SonarQube is LGPL licensed code quality inspection tool)*, you also need to download the SonarQube package from [here](http://www.sonarqube.org/downloads/) *(SonarQube Runner is not required)*

After the extraction you will need to start the local SonarQube server using either the shell or batch script located within the bin folder:
* **Linux** `./${your_extraction_folder}/sonar-3.7/bin/linux-x86-64/sonar.sh console`
* **Windows** `${your_extraction_folder}/sonar-3.7/bin/windows-x86-64/StartNTService.bat`

As soon as this server is started, it can be accessed via your browser on localhost:9000
Finally, in order to feed sonar with information about your local Sammelbox repository, you just have run the following command and wait until it is finished.
`mvn sonar:sonar`

After Maven is finished, just refresh your browser window. That's it! :-)

**PLEASE NOTE:** If you want to use the same Quality Profile than we do, then please use the rule set located in the project's root directory. The file is fittingly named "rules.csv"

In order to properly shutdown SonarQube you will need to run:
* **Linux** `./${your_extraction_folder}/sonar-3.7/bin/linux-x86-64/sonar.sh stop`
* **Windows** `${your_extraction_folder}/sonar-3.7/bin/windows-x86-64/StopNTService.bat`