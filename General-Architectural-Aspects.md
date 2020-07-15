This article is about some fundamental aspects in the API's artchitecture. It may help to understand the intention behind the design decisions and also gives you a entry point in coding and integration issues.

# Generative Approach
The backbone of the OpenSCENARIO API is represented by classes, enumerations and interfaces generated from a released OpenSCENARIO model. Therefore, the API is tightly coupled to the model.

This paradigm makes the API highly consistent to the UML model. If we have a class in the UML model called `LaneChangeTarget` we will find a corresponding interface `ILaneChangeTarget` in the package `net.asam.openscenario.v1_0.api`. If this class has a property called `relativeTargetLane`, we can be sure that there is a corresponding getter in the interface which is called `getRelativeTargetLane`. Consistently, if this model property `relativeTargetLane` is of the model type `RelativeTargetLane` the getter will return a result of `IRelativeTargetLane`.

As an example: `ILaneChangeTarget`
```java
/**
 * This is a automatic generated file according to the OpenSCENARIO specification version 1.0
 * <p>
 * From OpenSCENARIO class model specification:
 * Defines the target lane of the LaneChangeAction.
 * 
 * @author RA Consulting OpenSCENARIO generation facility
*/
public interface ILaneChangeTarget {

	/**
	 * From OpenSCENARIO class model specification:
	 * Lane change direction relative to entity's lane.
	 * @return value of model property relativeTargetLane
	*/
	public IRelativeTargetLane getRelativeTargetLane();

	/**
	 * From OpenSCENARIO class model specification:
	 * Lane change target lane number.
	 * @return value of model property absoluteTargetLane
	*/
	public IAbsoluteTargetLane getAbsoluteTargetLane();
}
```
This pattern is is applied to all classes, interfaces and enumerations of the model. Not even that, also the descriptions in the classes, interfaces, enumerations and properties are consistent with the model annotations from UML. The documentation in the javadoc is fully in synch with the annotations in the UML model. So, the generative approach offers great consistency with a single point of truth in the UML model rather than an imaginary 'copy and paste' consistency.

This leads to great efficiency and a clean architecture where more than 95% of the source code is automatically generated. This elevates productivity with about 80,000 lines of code created for the java project and allows transfer to other platforms like C++. Transfer comes with a fair amount of initial work as well as for keeping the platforms in synch over time.

# "Don't edit generated files" Policy
All generated files are located in the `java/generated` folder. These files must not be edited manually. Moreover it is recommended to see RA Consulting GmbH or ASAM e.V. for changes in the generated code.

# Generative Approach and Product Dimensions
Product dimensions can lead to a high amount of work for creating and maintaining product lines. For example a dimension could be the _programming platform_. In order to provide a product for different programming platforms, there might be a need for a single source of code and additional adapters to other platforms. Java and C++ might be coupled through JNI etc. Practically, this is often very painful. Java is not the #1 platform on desktop UI systems whereas C++ is often not allowed to run on backend servers. Using integrated java code in a C++ environment or using C++ in a java environment often feels unhandy and end up in the worst from both world: Our code is dependent on a java VM as well as on the binary platform. One solution is to maintain a common architecture with a single model and generators that take minimal amount to deploy the architecture to the different platforms. This is exactly where a generative approach has its strengh and an efficient workflow is able to produce and to maintain source code. Other product dimensions are _versions_ (1.0, 1.1, 2.0 etc.), operating systems (Linux, Mac, Windows), deployment platforms (Server, desktop, embedded) etc. In these multidimensional space (e.g. providing a native lib for mac and version 1.0) a generative approach is one way to manage dependencies and minimize the amount of work.

# Versioning as a Product Dimension
When supporting a standard, versioning is a product dimension that should be supported. Since we cannot look in the future and foresee the changes,  we still can be sure that changes happen. So, the worst case is not to be faced with incompatible changes of a new version, but a dead-end standard that does suffer from a bad change management. Therefore, even when our world is "version 1.0 only" right at that moment, we better have strategies for versioning, migration etc.. Change management is considered an important architectural aspect.

# Providing Compile Time Support
As described above, if code is generated consistently with the UML model, we have everything ready when using the API at compile time. We can use the classes, the interfaces and the methods that are provided right off-the-shelf. We may make use of the documentation, code completion and the compiler detects misspellings and inconsistencies right before we are able to run a error prone program. So, when we follow the paradigm that costs for error detection and fixes rise extremely along the development cycle of a software, it is best to detect our errors as soon as we write it (low fixing costs) rather than after having the software delivered to the customer (high fixing costs). In this sense, generating concrete artifacts, like classes, enumerations, interfaces and methods is not only consistent with the UMl model (single source of domain knowledge) but also a great way for managing quality and costs. So, let the compiler be you friend.

# Version Management and Namespaces
As said `versioning `is a dimension in our software product line and we better have strategies to support different versions of the standard with our software. Since we cannot rely on downward compatibility, there are different aspects when providing compatibility to multiple versions. E.g. to declare artifacts as _deprecated_ or we transparently map new versions to older versions. The OpenSCENARIO API relies heavily on namespaces for different versions. They provide maximum separation among the different version of the standard. In many cases data structures change. For example an `EntityAction` in version 1.0 might have some other semantic as `EntityAction` in version 2.0 (as said: we cannot foresee it). The OpenSCENARIO API's policy is that the complete set of artefacts (interfaces, classes, enumerations) are created for every single version. This means, that there is a `net.asam.openscenario.v1_0.api.IEntityAction` and another interface `net.asam.openscenario.v2_0.api.IEntityAction`. So, every version specific set of classes, enumeration and interfaces provided by the API is self-containted and completely independent from other versions. This has benefits and drawbacks. A benefit, as said, is that the different versions are greatly decoupled. Old versions are very stable and do not change over time. E.g. once released, `net.asam.openscenario.v1_0.api.IEntityAction` will not change. This means the domain knowledge, models and the API itself are snapshots of a released standard. As the domain knowledge evolves, this explicitly results in a new version of the standard, a new version of the model, and a new version of the API. 

# Drawback of Separating Versions
The drawback is that with every new version, we have to deal with a complete new set of artefacts. Once we have used `net.asam.openscenario.v1_0.api.IEntityAction` in our program and the semantics have not changed for version 2.0, we don't wanna integrate `net.asam.openscenario.v2_0.api.IEntityAction` in the same way. And it's even worse when we have a new set of 200+ interfaces. As we expect that there **are only a few semantic changes**, let's say in 10% of the classes, integrating a complete set of new classes might be an effort that does not justify the amount of work.

# Compile Time Support and Generic Interface
As said, the API propagates a clean separation of versions which results in different set of artefacts (classes, enumerations, interfaces) for each version. On the other hand, the API respects the need on being flexible at runtime and clearly identifies the extra amount of work that might result from integrating a whole new set of version dependent artefacts. Therefore, every class additionally supports the interface `IOpenScenarioFlexElement`. This interface itself is independent from a version and might be used when dealing with different version dependent sets is unhandy or inappropriate. The functions of these interface are usually used with version dependent keys which might be still supported in the future. If this is the case, they imply a minimum amount of work for integrating a new version. Especially, when only a few changes are made from version to version.
This, of course, comes on the expense of compile time support and can easily lead to runtime errors. So, using this interface, we should pay extra attention to changes because the compiler can't.

The example shows the usage of the interface:
This first line uses the compile time and type-safe interface `IFileHeader`
```java
net.asam.openscenario.v1_0.api.IFileHeader fileHeader = openScenario.getFileHeader();
```
The next line uses the flexible interface.
```java
IOpenScenarioFlexElement flexElement=((IOpenScenarioFlexElement) openScenario).getChildElement(OscConstants.ELEMENT__FILE_HEADER);
```
So, these two methods deliver the exact same object instance when applied to the same parent object. The main and important difference is that the second example could also return a `net.asam.openscenario.v1_2.api.IFileHeader` in the future, if `OscConstants.ELEMENT__FILE_HEADER` is still supported for version 1.2.

The next lines of code are still valid when the uml class `FileHeader` does not change from version 1.0 to version 1.2.
```java
IOpenScenarioFlexElement flexElement= openScenario.getOpenScenarioFlexElement().getChildElement(OscConstants.ELEMENT__FILE_HEADER);
Date date  = flexElement.getDateTimeProperty(OscConstants.ATTRIBUTE__DATE);
Integer minorRef = flexElement.getUnsignedShortProperty(OscConstants.ATTRIBUTE__REV_MINOR);
Integer majorRef = flexElement.getUnsignedShortProperty(OscConstants.ATTRIBUTE__REV_MAJOR);    
String description = flexElement.getStringProperty(OscConstants.ATTRIBUTE__DESCRIPTION);    
```

## Alternatives for Version Management
Consider to use the [Adapter-pattern](https://en.wikipedia.org/wiki/Adapter_pattern) before you integrate the API in your source code. As an alternative, contibute a set of adapters to the project in the future and make the adopters available for all OpenSCENARIO programmers.