### Requirements
* You must have access to a DataPower (physical or virtual) appliance as you must use the wsdl and xsd files provided by IBM which I cannot include in the project due to their licensing.
* Git must be installed on your machine (or you can use an alternative method to get a copy of the project).
* Maven must be installed on your machine.

### Clone the project with Git
Use your IDE to clone the project from GitHub or use the Git command-line client as shown below.  This will create a directory called 'datapower-api' in your current directory and will clone the project into that directory.   
 
`git clone https://github.com/conorgriffin/datapower-api.git`

### Add the files from the version of firmware you're using
From the appliance, download all files in the `store:///` directory with the prefix `xml-mgmt` and place them inside the project directory `src/main/wsdl`.  This project was used with DataPower Firmware version 7.1.0.4 and under that version the following files had that prefix.  **Note:** You may exclude the files with the `2004` version of the xsd/wsdl files as these are for backward compatibility.
* xml-mgmt-b2b.xsd
* xml-mgmt-base.xsd
* xml-mgmt-ops.xsd
* xml-mgmt.wsdl
* xml-mgmt.xsd

### Customise the project
The project currently references IBM DataPower firmware version 7.1.0.4.  If you are building a jar for any other firmware version you need to make a couple of changes as follows:  
* Update the version string in the `com.datapower.GetVersionInfo` main method to reference the correct version so that when the jar is executed it will report the version of firmware it was built to support.  
* Update the version in the `pom.xml` file to reference the correct version so that when the jar is built it will have the correct version name and also if you publish the jar to your local Maven repository you can fetch it by this version number when you use it as a dependency in other projects.

### Build the Java classes
Now that you have downloaded the project and copied the files from the IBM DataPower appliance into the correct directory, you just need to run a Maven build with the following goals:
* clean  
* package  

You can do this in your IDE if it supports Maven or you can do it at the command line as follows:  

`mvn clean package`

### Results
The build should produce a jar file under the project directory `target` named `datapower-api-7.1.0.4.jar`.  If you customised the version string because you were building for another DataPower firmware version then obviously the version strings will be different.  The Maven `package` command above will generate two source packages under the `src` directory in the project containing all the java classes built from the WSDL file.  These are the building blocks that you can combine to perform any sequence of administrative actions you need on DataPower appliances.  You can run the jar file with the command below to verify which version of firmware it was built for:  

`java -jar datapower-api-7.1.0.4.jar`