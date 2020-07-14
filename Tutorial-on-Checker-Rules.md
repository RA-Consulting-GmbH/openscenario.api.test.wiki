This tutorial is about, how to implement your own checker rules and apply them to a loaded tree.
# Checker Rules
Checker rules are constraints that apply either from the standard or from your own requirements. When you want to ensure authoring rules and guidelines that apply only for your company or your partner, checker rules are a good choice to ensure the rules and quality guidelines. With a minimal effort, you will implement your own checker rule, add it to tree and start the validation. Then the message logger will pick up any violation to your given rule. This tutorial will show you how to write your own checker rules.

# Checker API
The checker API consist mainly of an interface `ICheckerRule` that you can implement on your own purpose:

```java
/**
 * This represents a rule that can be applied to any model object instance.
 * It implements the command pattern. The rule is added to the type and applyRule 
 * is executed when the object has been filled.
 * 
 * @author Andreas Hege - RA Consulting
 * @param <T> An object type that is validated
 *
 */
public interface ICheckerRule<T extends IOpenScenarioModelElement > {
   /**
   * 
   * @param messageLogger logger to pick up the violations
   * @param object that will be subject of validation
   */
   public void applyRule(IParserMessageLogger messageLogger, T object);
}
```
Our first example will show you, how to ensure that the major revision is always 1 and the minor revision is always 0. If this rule is violated, you might want to issue a warning.

## Implementing the ICheckerRule interface 
The first step is to define a class `VersionCheckerRule` that implements the `ICheckerRule` with the generic type `IFileHeader`. `IFileHeader` is exactly the structure where you can access the majorRev and the minorRev field.

As we want to use this class for any combination of expected major revisions and minor revisions, we hand over these parameters in the constructor and store them in the instance.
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
The class must provide the `applyRule` method. Pleas note that the generic paramter type of object is now realized with the type `IFileHeader`
```java
@Override
public void applyRule(IParserMessageLogger messageLogger, IFileHeader object)
{
...
}
```
At this point, we are ready to implement our checks. First, let's get the major and the minor revision from the object o be violated and store them in local variables:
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

    if (revMajor == null  || revMinor == null || revMajor.intValue() != this.majorRev || revMinor.intValue() != this.minorRev)
    {
      ...
      // Issue a warning here

    }
}
```
When we want to issue a warning, we have the great possibility to add locations. The user can then trace the warning back to a line and to a column of the origonal file. So let's get the location from the `object`. We do this by requesting an `ILocator` adapter from the `object`. If an `ILocator` adapter is supported, we would get an instance of `ILocator`.<sup>1</sup>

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
<sup>1</sup>Be aware, that generally, there might be objects that do not support the `ILocator` adapter. E.g. if you load your sceanrio file from a binary file instead of an XML file, no text line information and no column information would be available.

The only thing that we are still missing is the warning to issue. We do this by adding an instance of a `FileContentMessage` with a message, an error level and a textmarker.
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

## How to apply rules during runtime
With our checker ready to be used we can apply the checker to a loaded `IOpenScenario` tree. Please see [Getting started](https://github.com/ahege/openscenario.api.test/wiki/Getting-started) on how a tree is loaded from a file.

```java
// the root of the tree is available in the IOpenScenario openScenario variable
// Instantiate a checker now
ScenarioCheckerImpl scenarioChecker = new ScenarioCheckerImpl();

// The sceanrio checker provided a method for every model type (here IFileHeader) to add CheckerRule       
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


