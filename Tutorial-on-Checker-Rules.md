This tutorial is about, how to implement your own checker rules to a tree that is already loaded with the library
# Checker Rules
Checker rules are constraints that apply either from the standard or from your own requirements. When you want to ensure authoring rules and guidelines that apply only for your company or your partner, checker rules are a good choice to ensure the rules and quality guidelines. With a minimal effort, you will implement your own checker rule, add it to tree and start the validation. Then the message logger will pick up any violation to your given rule. This tutorial will show you how to write your own checker rules.

# Checker API
The checker API consist mainly of an interface that you can implement on your own purpose:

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

