If you plan to integrate a new component using the Qanary methodology we have created a maven archetype that you can use to generate your project skeleton. To create a new wrapper for your Qanary component execute the following command:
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

This code out of the box will give you a web-service, with a REST-FUL interface aligned to the Qanary methodology, that automatically registers at the pipeline component so that everyone can see an use it. 

The general configuration file for this component can be found at [configuration file](https://github.com/WDAqua/Qanary/blob/master/qanary_component-example/src/main/resources/config/application.properties). Important variables are:

- server.port, defining at what port the web-service starts
- spring.application.name, defining the name of your component that will be seen in the pipeline component
- spring.boot.admin.url, defines where the the web-service tries to register

You have to change the variables accordingly. The actual functionality of your component has to be placed in [https://github.com/WDAqua/Qanary/blob/master/qanary_component-example/src/main/java/eu/wdaqua/qanary/examplecomponent/ExampleQanaryComponent.java]. You can look at any other component that was already implemented. A good choice is to take a component that has the same or similar functionality. A NED component is for example [AGDISTIS component](https://github.com/WDAqua/Qanary/blob/master/qanary_component-AGDISTIS-NED/src/main/java/eu/wdaqua/qanary/agdistis/Agdistis.java). 

We follow a 4 step subdivision.

1- Retrieve the information of the endpoint and the named graph. This is simple as:<br />
`String endpoint=QanaryMessage.getEndpoint().toASCIIString();`<br />
`String namedGraph=QanaryMessage.getInGraph().toASCIIString();`<br />
2- Retrieve the information from the named graph that are needed for your computations. For example if you need to retrieve the URI where the question is exposed you can do:<br />
`String sparql = "PREFIX qa:<http://www.wdaqua.eu/qa#> "`<br />
`		+"SELECT ?questionuri "`<br />
`		+"FROM <"+namedGraph+"> "`<br />
`		+"WHERE {?questionuri a qa:Question}";`<br />
`ResultSet result=selectTripleStore(sparql,endpoint);`<br />
`String uriQuestion=result.next().getResource("questionuri").toString();`<br />
3- Execute the actual computations.<br />
4- Push the computed information back to the triplestore using an appropriate annotation. <br /><br />

That's it.  