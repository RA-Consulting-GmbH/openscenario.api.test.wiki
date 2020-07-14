A great  source of how to start using the API might be the test sources under `./java/src/test/java`. 

Generally there are two major use cases for using the library.
* A a standalone checker. A command line application that is called to validate an OpenSCENARIO file.
* As an embedded library. Embedding the programming interface and the library to add read capability to your own programs.

# Standalone Checker
To use the library as a standalone program you would typically use the self-contained package `net.asam.openscenario.v1_0.reader-X.Y.Z-SNAPSHOT-jar-with-dependencies.jar`. See the [README.MD](https://github.com/ahege/openscenario.api.test/blob/master/README.md) file in the project root for building instructions.

The main class (net.asam.openscenario.v1_0.main.OpenScenarioChecker) is already set so you might start with:

`java -jar net.asam.openscenario.v1_0.reader-X.Y.Z-jar-with-dependencies.jar`

`\****************************************`  
`\* ASAM OpenSCENARIO 1.0 Checker (2020) *`  
`\****************************************`
  
`OpenScenarioChecker [option]`  
`Options:`  
`[input] input file name`  
`-v      program version`  

## Checking a file
`java -jar net.asam.openscenario.v1_0.reader-X.Y.Z-jar-with-dependencies.jar c:/temp/DoubleLaneChanger.xosc`  

`\****************************************`  
`\* ASAM OpenSCENARIO 1.0 Checker (2020) *`  
`\****************************************`  
`Checking c:\temp\DoubleLaneChanger.xosc` 
`Validation succeeded with 0 errors and 0 warnings.`  

A failing validation  
`java -jar net.asam.openscenario.v1_0.reader-X.Y.Z-jar-with-dependencies.jar c:/temp/DoubleLaneChangerWithUnknownParameter.xosc`  
`\****************************************`  
`\* ASAM OpenSCENARIO 1.0 Checker (2020) *`  
`\****************************************`  
`Checking c:\temp\DoubleLaneChangerWithUnknownParameter.xosc`  
`ERROR: Cannot resolve parameter 'UnknownParameter' (35,17)`  
`ERROR: Cannot convert 'wrongDouble' to a double. Number format error. (71,39)`  
`Validation failed with 2 errors and 0 warnings.`

## Showing the program version
`java -jar net.asam.openscenario.v1_0.reader-X.Y.Z-jar-with-dependencies.jar -v`
`\****************************************`  
`\* ASAM OpenSCENARIO 1.0 Checker (2020) *`  
`\****************************************`  
`Program version 1.0.0`

# Embedding the library
To use the OpenSCENARIO as an embedded library you would typicall use the compiled package that has third party dependencies `net.asam.openscenario.v1_0.reader-X.Y.Z-SNAPSHOT.jar`. See the [README.MD](https://github.com/ahege/openscenario.api.test/blob/master/README.md) file in the project root for building instructions. In this case you might want to manage the dependencied to third-party-libraries within your enclosing project. Please see `pom.xml` for third-party-dependencies.
```java
// Creating a message Logger to pick up the messages
SimpleMessageLogger messageLogger = new SimpleMessageLogger(ErrorLevel.INFO);
      
// Instantiating the factory
IScenarioLoaderFactory loaderFactory =
    new XmlScenarioLoaderFactory(getResourceFile("DoubleLaneChanger.xosc").getAbsolutePath());

// Creating the loader with a file resource locator (we are reading directly from a file system)
IScenarioLoader loader = loaderFactory.createLoader(new FileResourceLocator());
  
// Loading the scenario
IOpenScenario openScenario = (IOpenScenario)  loader.load(messageLogger).getAdapter(IOpenScenario.class);
  
// Check for errors
if (!messageLogger.getMessagesFilteredByWorseOrEqualToErrorLevel(ErrorLevel.ERROR).isEmpty())
{
    // Browse through the results
    IFileHeader fileHeader = openScenario.getFileHeader();
    System.out.println( "Major Revision :" + fileHeader.getRevMajor());
    System.out.println( "Minor Revision :" + fileHeader.getRevMinor());
}
```


