A great source of how to start using the API are the test sources under `./cpp/applications/openScenarioTester/V_1_0/src`.

---
**Remark:**
We have here two kinds of version:
1. The OpenSCENARIO standard version, currently 1.0, and
2. The version of the implementation X.Y.Z of standard 1.0 .
---


Generally there are two major use cases for using the library.
* **As a standalone checker**. A command line application that is called to validate an OpenSCENARIO file.
* **As an embedded library**. Embedding the programming interface and add read capability to our own application.

# Standalone Checker
To use the library as a standalone program we would typically use the compiled C++ binary `/cpp/build/output/Linux/Release/OpenScenarioReaderV_1_0`. See the [README.MD](https://github.com/ra-consulting-gmbh/openscenario.api.test/blob/master/README.md) file in the project root for building instructions.

For example the binary is located in the following directory, dependent on your development platform:
* Linux: `./cpp/build/output/Linux/Release/OpenScenarioReaderV_1_0`
* Windows `./cpp/build/output/x64/Release/OpenScenarioReaderV_1_0`

Navigate your command shell to the appropriate folder above and first execute the following command on Linux once to tell the runtime system where to find the dependent libraries:
```bash
$ export LD_LIBRARY_PATH=$LD_LIBRARY_PATH:.
```
Then start the OpenScenarioReaderV_1_0 with:
```bash
$ ./OpenScenarioReaderV_1_0
```
This will generate the following output:
```
****************************************
* ASAM OpenSCENARIO 1.0 Checker (2020) *
****************************************
OpenScenarioChecker [[{-i <filename>|-d <dirname>} [-p <paramfilename>]] | -v]
Options:
-i	<filename> file to be validated
-d      <directory> directory to be validated
-p	<paramfilename> a file with name/value pairs. One line per name/value pair. tab separated
-v	print program version
```  

## Checking a File
See [doc/examples/simpleExample](https://github.com/RA-Consulting-GmbH/openscenario.api.test/tree/master/doc/examples/simpleExample)
To test a particular file, e.g. `DoubleLaneChanger.xosc` execute the following command:
```bash
$ ./OpenScenarioReaderV_1_0 -i examples/simpleExample/SimpleExample.xosc
```
Result:
```
****************************************
* ASAM OpenSCENARIO 1.0 Checker (2020) *
****************************************
Checking 'examples/simpleExample/SimpleExample.xosc'
Validation succeeded with 0 errors and 0 warnings.
```
A failing validation
See [doc/examples/defectExample](https://github.com/RA-Consulting-GmbH/openscenario.api.test/tree/master/doc/examples/defectExample)
```bash
$ ./OpenScenarioReaderV_1_0 -i examples/defectExample/DefectExample.xosc
```
Result:
```
****************************************
* ASAM OpenSCENARIO 1.0 Checker (2020) *
****************************************
Checking 'examples/defectExample/DefectExample.xosc'
ERROR: Cannot resolve parameter 'DefectParameter' (41,53)
Validation failed with 1 errors and 0 warnings.
```
## Injecting Parameters
It is possible to inject parameters into the ASAM OpenSCENARIO checker. Use `-p` to specify a filename for the parameters.
See [doc/examples/injectedParamsExample](https://github.com/RA-Consulting-GmbH/openscenario.api.test/tree/master/doc/examples/injectedParamsExample)
```bash
$ ./OpenScenarioReaderV_1_0 -i examples/injectedParamsExample/InjectedParamsExample.xosc -p examples/injectedParamsExample/params.conf
```
In the parameter file (here `params.conf`) we define name/value pairs. One line per definition. '#' is used for comments. We use tab as a delimiter between name and value:
```
****************************************
* ASAM OpenSCENARIO 1.0 Checker (2020) *
****************************************
Used Parameters:
	EgoStartS	60
	HostVehicle	car_red
	TargetVehicle	car_white
Checking 'examples/injectedParamsExample/InjectedParamsExample.xosc'
Validation succeeded with 0 errors and 0 warnings.
```
## Showing the program version
```bash
$ ./OpenScenarioReaderV_1_0 -v
```
Result:
```
****************************************
* ASAM OpenSCENARIO 1.0 Checker (2020) *
****************************************
Program version 0.9.0
```
Telling us that this version supports OpenSCENARIO standard 1.0 and the version of the implementation is 0.9.0 .
# Embedding the Library
To use the OpenSCENARIO as an embedded library we use the compiled library  `libOpenScenarioLibV_1_0` on Linux and on Windows. Both libraries on Linux as well on Windows have third party dependencies. See the [README.MD](https://github.com/ra-consulting-gmbh/openscenario.api.test/blob/master/README.md) file in the project root for building instructions. We have the choice to either use either the
* **static version** of the library which then includes all third party libraries in one monolithic library file `libOpenScenarioV_1_0.a` on Linux and `libOpenScenarioV_1_0.lib` on Windows or we build the
* **shared version** of the library resulting in shared versions of the third party libraries which have to be linked to the project, too. Currently this are the two files `libOpenScenarioV_1_0.so.0.9.0` and `libantlr4-runtime.so.4.8` on Linux and `libOpenScenarioV_1_0.dll` and `libantlr4-runtime.dll` on Windows. 

For both static and shared versions `CMakeLists.txt` template files are already generated. The zip-file `openScenarioV_1_0.zip` contains templates for static and shared builds for both Linux and Windows.

## Example: Checking a single file
When checking a single file with no catalog implications, use the `XmlScenarioLoaderFactory` to create a loader.
```C++
// Creating a message logger to pick up the messages
auto msgLogger = std::dynamic_pointer_cast<NET_ASAM_OPENSCENARIO::IParserMessageLogger>(_messageLogger);
const auto kMessageLogger = std::make_shared<NET_ASAM_OPENSCENARIO::MessageLoggerDecorator>(msgLogger);

// Instantiating the factory
std::string fileName = _executablePath + "/" + kInputDir + "DoubleLaneChanger.xosc";
auto loaderFactory = NET_ASAM_OPENSCENARIO::V_1_0::XmlScenarioLoaderFactory(fileName);

// Creating the loader
auto loader = loaderFactory.CreateLoader(std::make_shared<NET_ASAM_OPENSCENARIO::FileResourceLocator>());

// Loading 
auto openScenario = std::static_pointer_cast<NET_ASAM_OPENSCENARIO::V_1_0::IOpenScenario>
	(loader->Load(kMessageLogger)->GetAdapter(typeid(NET_ASAM_OPENSCENARIO::V_1_0::IOpenScenario).name()));

//Check for errors
if (!kMessageLogger->HasErrors())
{
	// Browse through the results
	auto fileHeader = openScenario->GetFileHeader();
	std::cout << "Major Revision :" << fileHeader->GetRevMajor() << std::endl;
	std::cout << "Minor Revision :" << fileHeader->GetRevMinor() << std::endl;
}
```

## Example: Checking a file and resolve the imports from catalogs
When checking a file and resolve its imports from catalog, use the `XmlScenarioImportLoaderFactory` to create a loader. Then the catalog references are resolved and the errors and warnings from the catalog files are picked up in a separate logger.

```C++
// Creating a message Logger to pick up the messages
auto messageLogger = std::make_shared<NET_ASAM_OPENSCENARIO::SimpleMessageLogger>(NET_ASAM_OPENSCENARIO::ErrorLevel::INFO);

// create another messageLogger for logging the messages that occur from imported files
auto catalogMessageLogger = std::make_shared<NET_ASAM_OPENSCENARIO::SimpleMessageLogger>(NET_ASAM_OPENSCENARIO::ErrorLevel::INFO);

// Instantiating the factory
NET_ASAM_OPENSCENARIO::V_1_0::XmlScenarioImportLoaderFactory
	loaderFactory(catalogMessageLogger, _executablePath + "/" + kInputDir +
	"simpleImport/simpleImport.xosc");

// Creating the loader with a file resource locator (we are reading directly from a file system)
auto loader = loaderFactory.CreateLoader(std::make_shared<NET_ASAM_OPENSCENARIO::FileResourceLocator>());

// Loading the scenario
auto openScenario = std::static_pointer_cast<NET_ASAM_OPENSCENARIO::V_1_0::OpenScenarioImpl>(loader->Load(messageLogger)
	->GetAdapter(typeid(NET_ASAM_OPENSCENARIO::V_1_0::OpenScenarioImpl).name()));

// Get the list of scenario objects
auto scenarioObjects = openScenario->GetOpenScenarioCategory()->GetScenarioDefinition()
	->GetEntities()->GetScenarioObjects();

for (auto&& scenarioObject : scenarioObjects) 
{
	// Access the object that is imported from a catalog with the name "Ego"
	if (scenarioObject->GetName() == "Ego") 
	{
		// Get the catalog reference
		auto catalogReference = scenarioObject->GetEntityObject()->GetCatalogReference();

		if (catalogReference && catalogReference->GetEntryName() == "car_white")
		{
			auto catalogRef = catalogReference->GetRef();
			// Now check the type.
			if ( NET_ASAM_OPENSCENARIO::V_1_0::CatalogHelper::IsVehicle(catalogRef))
			{
				auto vehicle = NET_ASAM_OPENSCENARIO::V_1_0::CatalogHelper::AsVehicle(catalogRef);
				// Now you can access the resolved vehicle
				auto axles = vehicle->GetAxles();
				// get the additonal axles
				auto additionalAxles = axles->GetAdditionalAxles();
				if (additionalAxles.empty()) 
				{
					std::cout << "Ego has 2 axles (front, rear)";
				}
				else 
				{
					std::cout << "Ego has " << 2 + additionalAxles.size()
						<< " axles (front, rear and "
						<< additionalAxles.size()
						<< " addtional axles";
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

```C++
std::map<std::string, std::string> injectedParamters;
injectedParamters.emplace("testBoolean", "true");
injectedParamters.emplace("testInteger", "2");
injectedParamters.emplace("testUnsignedInt", "2");
injectedParamters.emplace("testString", "injected");
injectedParamters.emplace("testDateTime", "2018-02-24T10:00:00");
injectedParamters.emplace("testUnsignedShort", "2");
injectedParamters.emplace("testDouble", "2.0");

// Creating the loader with a file resource locator and the injected parameters
auto loaderFactory = NET_ASAM_OPENSCENARIO::V_1_0::XmlScenarioLoaderFactory(filename);
auto loader = loaderFactory.CreateLoader(std::make_shared<NET_ASAM_OPENSCENARIO::FileResourceLocator>());
auto ptr = loader->Load(_messageLogger, injectedProperties);
```
The injected parameter values override the default values in the scenario file.

Please be aware of the following restrictions
* The injected parameters must be declared globally. Otherwise a warning is issued.
* The values must be convertible to the target datatype of the declared parameter. The format must follow the format for XSD datatypes (as in the XML).
* If conversion fails, an error is issued.
* Only scenario definitions declare global parameters. It is not useful to declare them for catalogs.

Please see [TestInjectedParameters.h](https://github.com/RA-Consulting-GmbH/openscenario.api.test/blob/master/cpp/applications/openScenarioTester/v_1_0/src/TestInjectedParameters.h) for detailed tests on error handling.



