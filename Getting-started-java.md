A great source of how to start using the API might be the test sources under `./java/src/test/java`. 

Generally there are two major use cases for using the library.
* **As a standalone checker**. A command line application that is called to validate an OpenSCENARIO file.
* **As an embedded library**. Embedding the programming interface and add read capability to our own programs.

# Standalone Checker
To use the library as a standalone program we would typically use the self-contained package `net.asam.openscenario.v1_0.reader-X.Y.Z-jar-with-dependencies.jar`. See the [README.MD](https://github.com/ra-consulting-gmbh/openscenario.api.test/blob/master/README.md) file in the project root for building instructions.

The main class (net.asam.openscenario.v1_0.main.OpenScenarioChecker) is already set. Start with:

`java -jar net.asam.openscenario.v1_0.reader-X.Y.Z-jar-with-dependencies.jar`

```
\****************************************  
\* ASAM OpenSCENARIO 1.0 Checker (2020) *  
\****************************************  
Usage: [inputfile] [-paramsfile injectedParameterFile]|[-v]
inputfile  the file to be validated"
injectedParameterFile  a file with name value pairs. One line per name/value pair. tab separated
-v  program version
```  

## Checking a File
See [doc/examples/simpleExample](https://github.com/RA-Consulting-GmbH/openscenario.api.test/tree/master/doc/examples/simpleExample)  
  
`java -jar net.asam.openscenario.v1_0.reader-X.Y.Z-jar-with-dependencies.jar ./ScenarioExample.xosc`    

```
****************************************  
* ASAM OpenSCENARIO 1.0 Checker (2020) *  
****************************************  
Checking c:\temp\ScenarioExample.xosc  
Validation succeeded with 0 errors and 0 warnings.  
```
A failing validation
See [doc/examples/defectExample](https://github.com/RA-Consulting-GmbH/openscenario.api.test/tree/master/doc/examples/defectExample)  
   
`java -jar net.asam.openscenario.v1_0.reader-X.Y.Z-jar-with-dependencies.jar ./DefectExample.xosc`  


```
****************************************  
* ASAM OpenSCENARIO 1.0 Checker (2020) *  
****************************************  
Checking c:/temp/DefectExample.xosc  
ERROR: Cannot resolve parameter 'DefectParameter' (41,53)
Validation failed with 2 errors and 0 warnings.
```
## Injecting Parameters
See [doc/examples/injectedParamsExample](https://github.com/RA-Consulting-GmbH/openscenario.api.test/tree/master/doc/examples/injectedParamsExample)

It is possible to inject parameters into the ASAM OpenSCENARIO checker. Use `-paramsfile`to specify a filename for the parameters.  

`java -jar net.asam.openscenario.v1_0.reader-X.Y.Z-jar-with-dependencies.jar ./InjectedParamsExample.xosc -paramsfile params.conf`   

In the parameter file (here `params.conf`) we define name/value pairs. One line per definition. We use tab as a delimiter between name and value:
```
# Switch host vehicle and target vehicle
# HostVehicle -  Was: "car_white" override: "car_red"
# TargetVehicle -  Was: "car_red override: "car_white"

HostVehicle	car_red
TargetVehicle	car_white

# Overriding ego start speed (EgoStartS):
# EgoStartS -  Was: 50 override: 60
EgoStartS	60
```
Use # for comments.
```
****************************************
* ASAM OpenSCENARIO 1.0 Checker (2020) *
****************************************
Used Parameters:
        EgoStartS       60
        HostVehicle     car_red
        TargetVehicle   car_white
Checking '\InjectedParamsExample.xosc'
Validation succeeded with 0 errors and 0 warnings.
```
## Showing the program version
`java -jar net.asam.openscenario.v1_0.reader-X.Y.Z-jar-with-dependencies.jar -v`

```
****************************************  
* ASAM OpenSCENARIO 1.0 Checker (2020) *  
****************************************  
Program version 1.0.0
```
# Embedding the Library
To use the OpenSCENARIO as an embedded library we would typically use the compiled package that has third party dependencies `net.asam.openscenario.v1_0.reader-X.Y.Z.jar`. See the [README.MD](https://github.com/ra-consulting-gmbh/openscenario.api.test/blob/master/README.md) file in the project root for building instructions. In this case we might want to manage the dependencies to third-party-libraries within our enclosing project. Please see [maven`pom.xml`](https://github.com/ra-consulting-gmbh/openscenario.api.test/blob/master/java/pom.xml) for third-party-dependencies.

## Example: Checking a single file
When checking a single file with no catalog implications, use the `XmlScenarioLoaderFactory` to create a loader.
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

## Example: Checking a file and resolve the imports from catalogs
When checking a file and resolve its imports from catalog, use the `XmlScenarioImportLoaderFactory` to create a loader. Then the catalog references are resolved and the errors and warnings from the catalog files are picked up in a separate logger.

```java
// Creating a message logger to pick up the messages
SimpleMessageLogger messageLogger = new SimpleMessageLogger(ErrorLevel.INFO);

// create another message logger for picking up the messages that occur from imported files
SimpleMessageLogger catalogMessageLogger = new SimpleMessageLogger(ErrorLevel.INFO);

// Instantiating the factory
IScenarioLoaderFactory loaderFactory = new XmlScenarioImportLoaderFactory(
  catalogMessageLogger,getResourceFile("simpleImport/simpleImport.xosc").getAbsolutePath());

// Creating the loader with a file resource locator (we are reading directly from a file system)
IScenarioLoader loader = loaderFactory.createLoader(new FileResourceLocator());

// Loading the scenario
IOpenScenario openScenario = (IOpenScenario)  loader.load(messageLogger).getAdapter(IOpenScenario.class);

// Get the list of scenario objects
List<IScenarioObject> scenarioObjects = openScenario.
                                        getOpenScenarioCategory().
                                        getScenarioDefinition().
                                        getEntities().
                                        getScenarioObjects();


for (IScenarioObject scenarioObject: scenarioObjects)
{
  // Access the object that is imported from a catalog with the name "Ego"
  if (scenarioObject.getName().equals("Ego"))
  {
	  // Get the catalog reference
	  ICatalogReference catalogReference = scenarioObject.getEntityObject().getCatalogReference();
	  
	  if (catalogReference != null && catalogReference.getEntryName().equals("car_white"))
	  {
		  // Now check the type.
		  if (CatalogHelper.isVehicle(catalogReference.getRef()))
		  {
			IVehicle vehicle = CatalogHelper.asVehicle(catalogReference.getRef());
			// Now we can access the resolved vehicle
			IAxles axles = vehicle.getAxles();
			// get the additonal axles
			List<IAxle> additionalAxles = axles.getAdditionalAxles();
			if (additionalAxles == null || additionalAxles.size() == 0)
			{
			  System.out.println("Ego has 2 axles (front, rear)");
			}else
			{
			  System.out.println("Ego has "+ 
                                             (2+additionalAxles.size()) +
                                             " axles (front, rear and " +
                                             additionalAxles.size() +
                                             " addtional axles"
                                            );
			}
		  }
	  }
  }
}
```
## Example: Checking a file and inject parameter values from outside
OpenSCENARIO provide a mechanism to declare global parameters , right after the `FileHeader` element:
```xml
<OpenSCENARIO>	
  <FileHeader revMajor="1" revMinor="0" date="2020-07-24T10:00:00" description="Sample Scenario - parameter" author="ASAM"/>
  <ParameterDeclarations>
	  <ParameterDeclaration name="testBoolean" value="false" parameterType="boolean"/>
	  <ParameterDeclaration name="testInteger" value="1" parameterType="integer"/>
	  <ParameterDeclaration name="testUnsignedInt" value="1" parameterType="unsignedInt"/>
	  <ParameterDeclaration name="testString" value="testString" parameterType="string"/>
	  <ParameterDeclaration name="testDateTime" value="2017-02-24T10:00:00" parameterType="dateTime"/>
	  <ParameterDeclaration name="testUnsignedShort" value="5" parameterType="unsignedShort"/>
	  <ParameterDeclaration name="testDouble" value="1.1" parameterType="double"/>
  </ParameterDeclarations>
</OpenSCENARIO>
```
When loading a scenario, the API allows to override the default values from outside. We use a name value map and hand it over as an argument to the `load` method.

```java
Hashtable<String, String> injectedParameters = new Hashtable<String, String>();
injectedParameters.put("testBoolean", "true");
injectedParameters.put("testInteger", "2");
injectedParameters.put("testUnsignedInt", "2");
injectedParameters.put("testString", "injected");
injectedParameters.put("testDateTime", "2018-02-24T10:00:00");
injectedParameters.put("testUnsignedShort", "2");
injectedParameters.put("testDouble", "2.0");

// Creating the loader
IScenarioLoader loader = loaderFactory.createLoader(new FileResourceLocator());
// Load the scenario with the injected parameters
loader.load(messageLogger, injectedParamters);
```
The injected parameter values override the default values in the scenario file.

Please be aware of the following restrictions
* The injected parameters must be declared globally. Otherwise a warning is issued.
* The values must be convertible to the target datatype of the declared parameter. The format must follow the format for XSD datatypes (as in the XML).
* If conversion fails, an error is issued.
* Only scenario definitions declare global parameters. It is not useful to declare them for catalogs.

Please see [TestInjectedParameters.java](https://github.com/ra-consulting-gmbh/openscenario.api.test/blob/master/java/src/test/java/net/asam/openscenario/v1_0/test/TestInjectedParameters.java) for detailed tests on error handling.



