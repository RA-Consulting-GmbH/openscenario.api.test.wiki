A great  source of how to start using the API might be the test sources under `./java/src/test/java`. 

Generally there are two major use cases for using the library.
* A standalone checker. A stand alone application that is called to validate an OpenSCENARIO file.
* Including the API. Embedding the programming interface and the library to support read functionality to your own programs.

# Standalone Checker
To use the library as a standalone program you would typically use the self-contained package `net.asam.openscenario.v1_0.reader-X.Y.Z-SNAPSHOT-jar-with-dependencies.jar`. See the [README.MD](https://github.com/ahege/openscenario.api.test/blob/master/README.md) file in the project root for building instructions.

The main class (net.asam.openscenario.v1_0.main.OpenScenarioChecker) is already set so you might start the checker by typing:

`java -jar net.asam.openscenario.v1_0.reader-X.Y.Z-jar-with-dependencies.jar`

`\****************************************`  
`\* ASAM OpenSCENARIO 1.0 Checker (2020) *`  
`\****************************************`  
`OpenScenarioChecker [option]`  
`Options:`  
`[input] input file name`  
`-v      program version`  

## Checking a file
`java -jar net.asam.openscenario.v1_0.reader-X.Y.Z-jar-with-dependencies.jar c:\temp\DoubleLaneChanger.xosc`

`\****************************************`  
`\* ASAM OpenSCENARIO 1.0 Checker (2020) *`  
`\****************************************`  
Validation succeeded with 0 errors and 0 warnings.

A failing validation

`java -jar net.asam.openscenario.v1_0.reader-X.Y.Z-jar-with-dependencies.jar c:\temp\DoubleLaneChangerWithUnknownParameter.xosc`
`\****************************************`  
`\* ASAM OpenSCENARIO 1.0 Checker (2020) *`  
`\****************************************`    
`ERROR: Cannot resolve parameter 'UnknownParameter' (35,17)`  
`ERROR: Cannot convert 'wrongDouble' to a double. Number format error. (71,39)`  
`Validation succeeded with 2 errors and 0 warnings.`

## Showing the program version
`java -jar net.asam.openscenario.v1_0.reader-X.Y.Z-jar-with-dependencies.jar -v`
`\****************************************`  
`\* ASAM OpenSCENARIO 1.0 Checker (2020) *`  
`\****************************************`  
`Program version 1.0.0`



