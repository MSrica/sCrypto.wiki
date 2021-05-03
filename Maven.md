# Overview
Maven is add-on tool that can now be used for building and managing any Java-based project. Maven aims to gather current principles for best practices development and make it easy to guide a project in that direction.  
For example, specification, execution, and reporting of unit tests are part of the normal build cycle using Maven. Current unit testing best practices were used as guidelines:
* Keeping test source code in a separate, but parallel source tree
* Using test case naming conventions to locate and execute tests
* Having test cases setup their environment instead of customizing the build for test preparation

# POM.XML
The pom.xml file is the core of a project's configuration in Maven. It is a single configuration file that contains the majority of information required to build a project in just the way you want. 
It contains default values for most projects. Examples for this is the build directory, which is target; the source directory, which is src/main/java; the test source directory, which is src/test/java; and so on

The minimum requirement for a POM are the following:
* project root
* modelVersion - set to 4.0.0
* groupId - the id of the project's group
* artifactId - the id of the artifact (project)
* version - the version of the artifact under the specified group


```
<modelVersion>4.0.0</modelVersion>

<groupId>org.scrypto</groupId>
<artifactId>sCrypto</artifactId>
<version>0.1.0.</version>
```

After the minimum requirement, we have project inheritance part where we include our "dependencies", plugin's list, plugin's configurations and resources.
 
```
<dependency>
    <groupId>com.binance.api</groupId>
    <artifactId>binance-api-client</artifactId>
    <version>1.0.1</version>
</dependency>
<dependency>
    <groupId>orf.openjfx</groupId>
    <artifactId>javafx-graphics</artifactId>
    <version>11</version>
    <scope>test</scope>
</dependency>
```

# Usage
The reason why we choose to work with Maven is so our building tree can be as clean as possible as shown below.

<p align="center">
    <img src="https://github.com/MSrica/sCrypto/blob/main/documentation/pictures/sCrypto_tree.png" width="400">
</p>


Also it saved us a lot of work including binance-api and JavaFX modules by just adding them to the our project POM.XML file. Furthermore, when executing a task or goal, Maven looks for the POM in the current directory. It reads the POM, gets the needed configuration information, then executes the goal.