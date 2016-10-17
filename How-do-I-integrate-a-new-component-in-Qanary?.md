If you plan to integrate a new component using the Qanary methodology we have created a maven archetype that you can use to generate your project skeleton. First of all, go to the project folder `qanary-component-archetype` and run `mvn install`. This will install the maven archetype `qa.qanarycomponent-archetype` for creating new qanary wrappers in your local maven repository.

Afterwards, in order to create a new wrapper for your Qanary component execute the following command in the project root folder:
```
mvn archetype:generate \
       -DarchetypeGroupId=eu.wdaqua.qanary.component \
       -DarchetypeArtifactId=qa.qanarycomponent-archetype \
       -DarchetypeVersion=0.1.0 \
       -DgroupId=eu.wdaqua.qanary.component \
       -DartifactId=<your-project-name> \
       -Dversion=<your-project-version> \
       -Dpackage=<your-source-package> \
       -Dclassname=<your-component-name> \
       -DinteractiveMode=false
```

For example the following command
```
mvn archetype:generate \
       -DarchetypeGroupId=eu.wdaqua.qanary.component \
       -DarchetypeArtifactId=qa.qanarycomponent-archetype \
       -DarchetypeVersion=0.1.0 \
       -DgroupId=eu.wdaqua.qanary.component \
       -DartifactId=qa.qanary_component-MyComponent \
       -Dversion=0.0.1 \
       -Dpackage=eu.wdaqua.qanary.mypackage \
       -Dclassname=MyComponent \
       -DinteractiveMode=false
```
will generate a project with name `qanary_component-MyComponent` the following structure:
```
.
├── docker
|   └── Dockerfile
├── src
|   ├── main
|       ├── java
|           └── eu.wdaqua.qanary.mypackage
|               ├── Application.java
|               └── MyComponent.java
|       └── resources
|           ├── config
|               └── application.properties
|           └── templates
|               └── description.html
|   └── test
|       └── eu.wdaqua.qanary.test
|       └── TestQanaryServiceController.java
└── pom.xml
```

This code out of the box will give you a web-service, with a RESTful interface aligned to the Qanary methodology, that automatically registers at the pipeline component so that everyone can see and use it. Follow the instructions inside the code and configuration files. 

The general configuration file for this component is `application.properties`. Important variables are the following:

- `server.port`, defining at what port the web-service starts
- `spring.application.name`, defining the name of your component that will be seen in the pipeline component
- `spring.boot.admin.url`, defines where the the web-service tries to register

You have to change the variables accordingly. You can look at any other component that was already implemented. A good choice is to take a component that has the same or similar functionality. A NED component is for example [AGDISTIS component](https://github.com/WDAqua/Qanary/blob/master/qanary_component-AGDISTIS-NED/src/main/java/eu/wdaqua/qanary/agdistis/Agdistis.java). 

We follow a 4 step methodology.

1- Retrieve the information of the endpoint and the named graph. This is simple as:
```
String endpoint=QanaryMessage.getEndpoint().toASCIIString();
String namedGraph=QanaryMessage.getInGraph().toASCIIString();
```
2- Retrieve the information from the named graph that are needed for your computations. For example if you need to retrieve the URI where the question is exposed you can do:
```
String sparql = "PREFIX qa:<http://www.wdaqua.eu/qa#> "
		+"SELECT ?questionuri "
		+"FROM <"+namedGraph+"> "
		+"WHERE {?questionuri a qa:Question}";
ResultSet result=selectTripleStore(sparql,endpoint);
String uriQuestion=result.next().getResource("questionuri").toString();
```
3- Execute the actual computations.<br>
4- Push the computed information back to the triplestore using an appropriate annotation.

That's it.  