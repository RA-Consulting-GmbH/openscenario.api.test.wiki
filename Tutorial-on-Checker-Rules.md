This tutorial assists when implementing our own checker rules and apply them to a loaded tree.
It applies to the java platform and shows the overall principles. It can weasily be transferred to other supported programming platform.
# Checker Rules
Checker rules are constraints on model object instances that are either defined implicitly in the standard or can be adopted to our own needs. Whenever we want to ensure authoring rules and guidelines that apply for our company or our partners, the checker rules API is a good choice to implement our own validation. With a minimal effort, we will implement our own checker rules, add it to a checker and start the validation of our loaded tree. A message logger will pick up any violation to our given rules with the exact location pointing to the original file. This tutorial will show how to write our own checker rules.

# Checker Rules API
The backbone of the checker rules API is the interface `ICheckerRule`. By implementing this interface we write our own checker rules:

```java
/**
 * This represents a rule that can be applied to any model object instance.
 * It implements the command pattern. The rule is added to the type and applyRule 
 * is executed during runtime.
 * 
 * @author Andreas Hege - RA Consulting
 * @param <T> An object type that is validated
 *
 */
public interface ICheckerRule<T extends IOpenScenarioModelElement > {
   /**
   * Applies validation to a specific type.
   * @param messageLogger logger to pick up the violations
   * @param object that will be subject of validation
   */
   public void applyRule(IParserMessageLogger messageLogger, T object);
}
```
## First example
Our first example will show, how to ensure that the major revision is always 1 and the minor revision is always 0. If this rule is violated, a warning is issued.

### Implementing the ICheckerRule interface 
The first step is to define a class `VersionCheckerRule` that implements the `ICheckerRule` with the generic type `IFileHeader`. `IFileHeader` is the model type where to access the `majorRev` and the `minorRev` property.

As we want to use this class for any combination of expected major revisions and minor revisions, we hand over the expectes major revison and the expected minor revision to the constructor and store them in the instance.
```java
public class VersionCheckerRule implements ICheckerRule<IFileHeader>
{
  private int majorRev;
  private int minorRev;
  
  /**
   * @param majorRev The expected major revision
   * @param minorRev The expected minor revision
   */
  public VersionCheckerRule(int majorRev, int minorRev)
  {
    super();
    this.majorRev = majorRev;
    this.minorRev = minorRev;
  }
  ....
}
```
The class must implement the `applyRule` method. Please note that the generic parameter type of object is now realized with the type `IFileHeader`
```java
@Override
public void applyRule(IParserMessageLogger messageLogger, IFileHeader object)
{
...
}
```
At this point, we are ready to implement our checks. First, let's get the major revision and the minor revision from the `object` and store them in local variables:
```java
@Override
public void applyRule(IParserMessageLogger messageLogger, IFileHeader object)
{
    Integer revMajor = object.getRevMajor();
    Integer revMinor = object.getRevMinor();
    ...
}
```
Now compare them with the expected values:
```java
@Override
public void applyRule(IParserMessageLogger messageLogger, IFileHeader object)
{
    Integer revMajor = object.getRevMajor();
    Integer revMinor = object.getRevMinor();

    if (revMajor == null  || 
        revMinor == null || 
        revMajor.intValue() != this.majorRev || 
        revMinor.intValue() != this.minorRev)
    {
      ...
      // Issue a warning here

    }
}
```
When we issue a warning, we have the great possibility to add locations. The user can then trace the warning back to a line and to a column of the original file. So let's get the location from the `object`. We do this by requesting an `ILocator` adapter from the `object`. If an `ILocator` adapter is supported, we would get an instance of `ILocator`.<sup>1</sup>

```java
public void applyRule(IParserMessageLogger messageLogger, IFileHeader object)
{
    Integer revMajor = object.getRevMajor();
    Integer revMinor = object.getRevMinor();

    if (revMajor == null  || revMinor == null || revMajor.intValue() != this.majorRev || revMinor.intValue() != this.minorRev)
    {
      ...
      ILocator locator = (ILocator) object.getAdapter(ILocator.class);
      Textmarker textmarker = null;
      
      if (locator != null)
      {
          textmarker = locator.getStartMarker();
          
      }
      // Issue a warning here
     }
}
```
<sup>1</sup>Please note, there might be objects that do not support the `ILocator` adapter. E.g. when the scenario is loaded from a binary file instead of an XML file. In this case, no text line information and no column information would be available. If we are loading our files from XML, we do not have to pay attention to this fact.

The only thing that we are still missing is the warning to be issued. We are adding an instance of a `FileContentMessage` with a message, an error level and a textmarker.
```java
public void applyRule(IParserMessageLogger messageLogger, IFileHeader object)
{
    Integer revMajor = object.getRevMajor();
    Integer revMinor = object.getRevMinor();

    if (revMajor == null  || revMinor == null || revMajor.intValue() != this.majorRev || revMinor.intValue() != this.minorRev)
    {
      ...
      ILocator locator = (ILocator) object.getAdapter(ILocator.class);
      Textmarker textmarker = null;
      
      if (locator != null)
      {
          textmarker = locator.getStartMarker();
          
      }
      // Issue a warning here
      messageLogger.logMessage(new FileContentMessage("Major revision and minor revision are expected to be "+majorRev+" and "+minorRev ,                        
                                                       ErrorLevel.WARNING, 
                                                       textmarker
                                                      ));
     }
}
```
That's it. Our checker is now ready to be used.

### How to apply rules during runtime
With our checker ready to be used, we can apply the checker rule to a loaded `IOpenScenario` tree. Please see [Getting started](https://github.com/ra-consulting-gmbh/openscenario.api.test/wiki/Getting-started) on how a tree is loaded from a file.

```java
// the root of the tree is available in the IOpenScenario openScenario variable
// Instantiate a checker now
ScenarioCheckerImpl scenarioChecker = new ScenarioCheckerImpl();

// The scenario checker provided a method for every model type (here IFileHeader) to add CheckerRule       
scenarioChecker.addFileHeaderCheckerRule(new VersionCheckerRule(1, 0));

// Create a message logger to pick up the messages
SimpleMessageLogger simpleMessageLogger = new SimpleMessageLogger(ErrorLevel.INFO);

// Now call the checkScenario method to check the tree
scenarioChecker.checkScenario(simpleMessageLogger, openScenario);

// Now check the picked up messages
for (FileContentMessage message : simpleMessageLogger.getMessages())
{
  // do somethong with the messaged that are picked up during the check
}
```

We do not need to travers through the tree and search for instances. The scenario checker sequentially applies the rule to any instance of the designated type we realized in our checker rule (here, `IFileHeader`). In our example it is obvious that only one instance of `IFileHeader` exists in the tree. For other types like `IAct`, `IEvent` etc. many instances may available in the tree and every instance is checked.

## Example: Ensure "Ego" is defined in the scenario.
This example shows how to ensure that a scenario object with the name "Ego" is defined. Otherwise an error is issued. There is definitly a little bit more work to do here, but it should be straight forward after completing the example above. Obviously `IEntities` (with its instances of `IScenarioObject`) is the right type to check.
```java
public class EgoCheckerRule implements ICheckerRule<IEntities>
{
...
}
```
The `applyRule` looks like this:

```java
@Override
 public void applyRule(IParserMessageLogger messageLogger, IEntities object)
 {
    boolean isEgoDefined = false;

    // We are adding the validation code here
    List<IScenarioObject> scenarioObjects = object.getScenarioObjects();
    if (scenarioObjects != null && !scenarioObjects.isEmpty())
    {
      for (IScenarioObject scenarioObject : scenarioObjects)
      {
        if (scenarioObject.getName().toLowerCase().contentEquals("ego"))
        {
          isEgoDefined = true;
          break;
        }
      }
    }

    if (!isEgoDefined)
    {
      ILocator locator = (ILocator) object.getAdapter(ILocator.class);
      Textmarker textmarker = null;

      if (locator != null)
      {
        textmarker = locator.getStartMarker();

      }
      messageLogger.logMessage(new FileContentMessage("No ego vehicle defined", ErrorLevel.ERROR, textmarker));
    }
}
```
The rule is added by
```java
scenarioChecker.addEntitiesCheckerRule(new EgoCheckerRule());
```
# Further Checker Rules
As we've seen in the examples, many useful checkings may apply to an OpenSCENARIO model instance. Unfortunately, OpenSCENARIO defines relatively few constraints in the model or in the user guide (repectively there is no explicit checker rule concept but a lot of implicit constraints in the user guide). Nevertheless, some checkings are essential and the checker rule API is the tool to ensure these rules.

Some examples:
- Ensure a naming convention for the object names (e.g. ensure camel-case notation)
- Ensure unique naming in a list of objects (e.g. unique names for scenario objects, so "ego" cannot be defined twice. Unique names of evens in a maneuver, etc.)
- Other constraints that are not exlicitly defined in the standard but reduce ambiguity.
# Range Checker Rules: Built-In Validation for Ranges
Defining a primitive datatype like 'unsigned int' or 'double' does already represent an important constraint when a property of a class is defined. Many properties have further range constraints that are documented in the annotations of the properties e.g. the property `delay` in the model class `Condition` must be zero or greater than zero. The annotation says about the property `delay` that is of type `double': 'Time elapsed after the edge condition is verified, until the condition returns true to the scenario. Unit: s; Range: [0..inf[.'
The OpenSCENARIO API defines all the range properties as built-in checker rules that can be applied by any user of the library.

Please see these corresponding classes if you are interested in the details:

* net.asam.openscenario.v1_0.checker.range.RangeCheckerHelper;
* net.asam.openscenario.v1_0.test.TestRangeChecker