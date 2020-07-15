Welcome to the OpenSCENARIO Wiki!  
There are a couple of principles that server as a guideline upon the design of the OpenSCENARIO API.
* **The library should be easy to use**. Inner strategies, e.g. resolution of $-notated parameters or catalog imports are hidden behind a API.
* **Consistency with the standard**. The artefact (classes, enumerations, interfaces, annotations) are highly corresponing to the domain data model in the standard.
* **Extension points**. The API defines extension points that enables the user to program extensions to the library. E.g. with the checker rules framework, the user is able to define its own rules to validate an OpenSCENARIO file.
* **Multi programming platform availability**. The API, its architecture and its implementation, can be transferred to multiple programming platforms. It starts with a Java implementation, followed by a C++ and maybe Python in the future.