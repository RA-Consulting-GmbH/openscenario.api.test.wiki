Like in code projects, testing the validity, the quality and the integrity of scenario file regularly and automatically is a great idea. Continuous Integration (CI) features of the ASAM OpenSCENARIO API support the customized and automated testing of OpenSCENARIO files

OpenSCENARIO API CI features support different and various aspected of validation and automation. The core consists of a customized executable that is able to check directories for scenario files. This executable may be integrated in various CI environments like:

* Github actions
* Jenkins integrations
* docker containers
* ...

# Running the checker
`net.asam.openscenario.v1_0.main.OpenScenarioCiChecker`is an executable java class for continuous integration checks. It basically checks a set of directories and exits with a code that is unequal to zero, when the validation of any checked file fails.

(This example is for the Windows command line, please use linux specific shell commands when running from linux)

 * Follow the [Building the Sources](https://github.com/RA-Consulting-GmbH/openscenario.api.test/blob/master/README.md#java) instructions.
 * Change to the `target` folder of the project:
```
d:\clonedProjectFolder\java>cd target
```
 * Add the installed jar file to the classpath.
```
d:\clonedProjectFolder\java\target>set CLASSPATH=net.asam.openscenario.v1_0.reader-X.Y.Z-jar-with-dependencies.jar
```
 * Start the executable
```
Start executing the checker without any command line argument.
```
d:\clonedProjectFolder\java\target>java net.asam.openscenario.v1_0.main.OpenScenarioCiChecker
```
*******************************************
* ASAM OpenSCENARIO 1.0 CI Checker (2020) *
*******************************************
Usage: [[-conf <confFileName> -d <baseDirectory>]| -v]
Options:
	-conf  <confFileName> configuration file
	-d     <baseDirectory> base directory for checks
	-v     print program version
```
This gives you an idea about the expected program arguments

**-conf <confFileName>**  
The name of the configuration file, where you specify subdirectories, suffixes of the files to be checked, injected parameters and customer defined checker rules.

**-d <baseDirectory>**  
The base directory to be checked.  

**-v**  
Printing out the version.  

## Exit codes
The following exit codes are issued:
0 - Success, Every check was successful.  
1 - Error occured, either errors with any configuration or validation failed for any of the tested files.  
2 - Empty command line.  
3 - Version printed (-v argument).  

# Configuration parameters
The configuration is specified in a yaml formatted file. The following parameters are expected:

**directoryList**   
A list of directories that hold the sceanrio files to check. Each directory must be a sub-directory of the base directory specified in the command line parameter `-d <basedir>`.
Default value when omitted: All files in the base directory are checked recursively.

Example:
```yaml
directoryList:
  - directoryToCheck
```

**suffixList**  
A list of suffixes to filter the scenario files to be checked.
Default value when omitted: all files are included

Example:
```yaml
suffixList:
  - xosc
  - osc
```

**parameterMap**  
A list of name value pairs that define the parameters that are injected in scenario files (not used for catalogs, see [Injecting parameters](https://github.com/RA-Consulting-GmbH/openscenario.api.test/wiki/Getting-started-java#injecting-parameters)).
Default value when omitted: No parameter is injected.

Example:
```yaml
parameterMap:
  exampleBoolean: true
  exampleInteger: 2
  exampleUnsignedInt: 2
  exampleString: injected
  exampleDateTime: 2018-02-24T10:00:00
  exampleUnsignedShort: 2
  exampleDouble: 2.0
```

**checkerRuleFactoryClassName**  
The class name of the `IScenarioCheckerFactory` implementation to load at runtime. The created checker is applied to the loaded scenario.
Default value when omitted: No customized checker is involved.

Example:
```yaml
checkerRuleFactoryClassName: net.asam.openscenario.checker.ExampleScenarioCheckerFactory
```

**handleWarningsAsErrors**
If this flag set to `true` warnings will result in exit code 1 which indicates an error. Otherwise, warnings will not automatically lead to validation errors.
Default value when omitted: false

Example:
```yaml
handleWarningsAsErrors: true
```

# Simple Example
A simple example is listed [here](https://github.com/RA-Consulting-GmbH/openscenario.api.test/tree/ci-changes-standalone-checker/doc/examples).
It contains a simple configuration file and a directory to be checked. The directory has one scenario and a couple of catalogs in its subdirctory catalogs.

This is the file structure of the example.

```
|-ciExampleSimple
  |- directoryToCheck
    |- Catalogs
      |- DriverCatalog.xosc
      |- RouteCatalog.xosc
      |- VehicleCatalog.xosc
    |- OpenSCENARIO.xsd
    |- simpleImport.xosc
  |- conf.yml
```
This is the configuraton file:
```yaml
directoryList:
  - directoryToCheck

suffixList:
  - xosc
  - osc
 
parameterMap:
  exampleBoolean: true
  exampleInteger: 2
  exampleUnsignedInt: 2
  exampleString: injected
  exampleDateTime: 2018-02-24T10:00:00
  exampleUnsignedShort: 2
  exampleDouble: 2.0
```
## Running the example
(This is shown using the windows command line).

 * Follow the [Building the Sources](https://github.com/RA-Consulting-GmbH/openscenario.api.test/blob/master/README.md#java) instructions.
 * Change to the `target` folder of the project:
```
d:\clonedProjectFolder\java>cd target
```
 * Add the installed jar file to the classpath.
```
d:\clonedProjectFolder\java\target>set CLASSPATH=net.asam.openscenario.v1_0.reader-X.Y.Z-jar-with-dependencies.jar
```
 * Start the executable
```
d:\clonedProjectFolder\java\target>java net.asam.openscenario.v1_0.main.OpenScenarioCiChecker  -conf "../../doc/examples/ciExampleSimple/conf.yml" -d "../../doc/examples/ciExampleSimple"
```
This will give you the following output:
```
*******************************************
* ASAM OpenSCENARIO 1.0 CI Checker (2020) *
*******************************************
Used Parameters:
        exampleBoolean     true
        exampleDateTime    2018-02-24T10:00:00
        exampleDouble      2.0
        exampleInteger     2
        exampleString      injected
        exampleUnsignedInt 2
        exampleUnsignedShort       2
Checking '..\..\doc\examples\ciExampleSimple\directoryToCheck\Catalogs\DriverCatalog.xosc'
Validation succeeded with 0 errors and 0 warnings.

Checking '..\..\doc\examples\ciExampleSimple\directoryToCheck\Catalogs\RouteCatalog.xosc'
Validation succeeded with 0 errors and 0 warnings.

Checking '..\..\doc\examples\ciExampleSimple\directoryToCheck\Catalogs\VehicleCatalog.xosc'
Validation succeeded with 0 errors and 0 warnings.

Checking '..\..\doc\examples\ciExampleSimple\directoryToCheck\simpleImport.xosc'
Validation succeeded with 0 errors and 0 warnings.

Exit code: 0
```
# Advanced example: Adding customized checker rules
An advanced example is listed [here](https://github.com/RA-Consulting-GmbH/openscenario.api.test/tree/ci-changes-standalone-checker/doc/examples/ciExampleCustomChecker):

This is the file structure of the example (Like the simple example added src/net/asam/opensceanrio/checker/ExampleScenarioCheckerFactory.java).

```
|-ciExampleSimple
  |- directoryToCheck
    |- Catalogs
      |- DriverCatalog.xosc
      |- RouteCatalog.xosc
      |- VehicleCatalog.xosc
    |- OpenSCENARIO.xsd
    |- simpleImport.xosc
  |- src
    |- net
      |- asam
        |- openscenario
          |- checker
            |- ExampleScenarioCheckerFactory.java
    |- OpenSCENARIO.xsd
    |- simpleImport.xosc
  |- conf.yml
```
This is the configuraton file. We added the `checkerRuleFactoryClassName` property:
```yaml
directoryList:
  - directoryToCheck

suffixList:
  - xosc
  - osc
 
parameterMap:
  exampleBoolean: true
  exampleInteger: 2
  exampleUnsignedInt: 2
  exampleString: injected
  exampleDateTime: 2018-02-24T10:00:00
  exampleUnsignedShort: 2
  exampleDouble: 2.0

checkerRuleFactoryClassName: net.asam.openscenario.checker.ExampleScenarioCheckerFactory
handleWarningsAsErrors: true
```
## Implementation

The implementation is very easy. You have to implement the ´IScenarioCheckerFactory` interface and poplate the `create()` method:

```java
package net.asam.openscenario.checker;

import net.asam.openscenario.v1_0.checker.IScenarioChecker;
import net.asam.openscenario.v1_0.checker.IScenarioCheckerFactory;

public class ExampleScenarioCheckerFactory implements IScenarioCheckerFactory{

  @Override
  public IScenarioChecker create() {
    return null;
  }

}
```

First, add an instance of `ScenarioCheckerImpl`

```java
public class ExampleScenarioCheckerFactory implements IScenarioCheckerFactory{

  @Override
  public IScenarioChecker create() {
    ScenarioCheckerImpl scenarioCheckerImpl = new ScenarioCheckerImpl();
    return scenarioCheckerImpl;
  }

}
```
Now, we add a customer defined checker. We are using the example `VersionChecker` that is part of the delivery and explained [here](https://github.com/RA-Consulting-GmbH/openscenario.api.test/wiki/Tutorial-on-Checker-Rules). It simply checks the minor revision and the major revision of the standard.

```java
public class ExampleScenarioCheckerFactory implements IScenarioCheckerFactory{

  @Override
  public IScenarioChecker create() {
    ScenarioCheckerImpl scenarioCheckerImpl = new ScenarioCheckerImpl();
    scenarioCheckerImpl.addFileHeaderCheckerRule(new VersionCheckerRule(1, 0));
    return scenarioCheckerImpl;
  }

}
```

## Running the example
(This is shown using the windows command line).

 * Follow the [Building the Sources](https://github.com/RA-Consulting-GmbH/openscenario.api.test/blob/master/README.md#java) instructions.
 * Change to the `target` folder of the project:
```
d:\clonedProjectFolder\java>cd target
```
 * Make a directory for the compiled code
```
mkdir "..\..\doc\examples\ciExampleCustomChecker\classes"
```
 * Add the installed jar file to the classpath.
```
d:\clonedProjectFolder\java\target>set CLASSPATH=net.asam.openscenario.v1_0.reader-X.Y.Z-jar-with-dependencies.jar
```
 * Compile the code
```
javac  ..\..\doc\examples\ciExampleCustomChecker\src\net\asam\openscenario\checker\ExampleScenarioCheckerFactory.java -d ..\..\doc\examples\ciExampleCustomChecker\classes
```
 * Add the compiled class to the classpath
```
set CLASSPATH=%CLASSPATH%;..\..\doc\examples\ciExampleCustomChecker\classes
```
 * Start the executable
```
d:\clonedProjectFolder\java\target>java net.asam.openscenario.v1_0.main.OpenScenarioCiChecker  -conf "../../doc/examples/ciExampleCustomChecker/conf.yml" -d "../../doc/examples/ciExampleCustomChecker"
```
Now see the checker included in your validation:


```
*******************************************
* ASAM OpenSCENARIO 1.0 CI Checker (2020) *
*******************************************
Used Parameters:
        exampleBoolean  true
        exampleDateTime 2018-02-24T10:00:00
        exampleDouble   2.0
        exampleInteger  2
        exampleString   injected
        exampleUnsignedInt      2
        exampleUnsignedShort    2
Checking '..\..\doc\examples\ciExampleCustomChecker\directoryToCheck\Catalogs\DriverCatalog.xosc'
WARNING: Major revision and minor revision are expected to be 1 and 0 (19,2)
Validation succeeded with 0 errors and 1 warnings.

Checking '..\..\doc\examples\ciExampleCustomChecker\directoryToCheck\Catalogs\RouteCatalog.xosc'
WARNING: Major revision and minor revision are expected to be 1 and 0 (19,2)
Validation succeeded with 0 errors and 1 warnings.

Checking '..\..\doc\examples\ciExampleCustomChecker\directoryToCheck\Catalogs\VehicleCatalog.xosc'
WARNING: Major revision and minor revision are expected to be 1 and 0 (19,2)
Validation succeeded with 0 errors and 1 warnings.

Checking '..\..\doc\examples\ciExampleCustomChecker\directoryToCheck\simpleImport.xosc'
WARNING: Major revision and minor revision are expected to be 1 and 0 (19,2)
Validation succeeded with 0 errors and 1 warnings.

Exit code: 1
```
For all the files the checker detects a warning: 

```
Major revision and minor revision are expected to be 1 and 0 (19,2)
```

due to the outdated version 0.9 that is still defined in the files:

```xml
<FileHeader revMajor="0" revMinor="9" date="2017-06-09T10:00:00" description="Cut-in" author="SimS"/>
  
```

This is the result of the included customized checker.

Please mention that the exit code is 1, as we defined `handleWarningsAsErrors: true` in the configuration file.


