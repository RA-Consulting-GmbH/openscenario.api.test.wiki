# Generative Approach
The core principle of the OpenSCENARIO API is generating classes and interfaces from a released OpenSCENARIO model. So, in principle the API is tightly coupled to the model. Better: To a version of model. 

This paradigm makes the API highly consistent to the UML model. So, if you find a class in the UML model called `EntityAction` you will find a corresponging interface `IEntityAction` in the package `net.asam.openscenario.v1_0.api`. If this class has a property called `addEntityAction`, you can be sure that there is a corresponding getter in the interface which is called `getAddEntityAction`. Consistently, if this model property `addEntityAction` is of the model type `AddEntityAction` the getter will return a result of `IAddEntityAction`.

This is the same among classes, interfaces and enumerations. Not even that, also the descriptions in the classes, interfaces, enumerations and properties are consistent with the model annotations from UML. The documentation in the javadoc is fully in synch with the annotations in the UML model. So, the generative approach offers great consistency with no copy and paste but a single point of truth that has its roots in the UML model.

This leads to great efficiency and a clean architecture where more than 95% of the source code are automatically generated. This elevates productivity with about 80.000 lines of code created for the java project and allows transfer to other platforms like C++ with a fair amount of initla work as well as keeping the platforms in synch over time.

All generated files are located in the java/generated location. This files should not be edited manually. Moreover it is recommended to see RA Consulting to talk about genrated features.
