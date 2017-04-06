This page illustrates step by step procedure of integrating a new component into Qanary architecture.

To illustrate rapid engineering of QA Systems using Qanary Architecture, we provide demo of the creation of a component for answering the question ** “What is the real name of Batman”**, i.e., a component that identifies relation present in input question. For instance, in the question “What is the real name of Batman”, the component identifies _dbp:alterEgo_ as relation, i.e., a DBpedia property. The component can be integrated in Qanary ecosystem by wrapping the functionality into a Qanary component and to create Qanary QA system to create Qanary QA system ned step by step procedure:
* Checkout the Qanary project from Github(git clone https://github.com/WDAqua/Qanary)
* In project folder qanary-component-archetype, run mvn install. This installs the Maven archetype qa.qanarycomponent-archetype for creating new Qanary components in the local maven repository.
* To create a new wrapper for new Qanary component, execute the following command in the project root folder: 
* mvn archetype:generate \ -DarchetypeGroupId=eu.wdaqua.qanary.component \ -DarchetypeArtifactId=**qa.qanarycomponent-archetype** \ -DarchetypeVersion=0.1.0 \ -DgroupId=eu.wdaqua.qanary.component \ -DartifactId=qanary_component-realnamerelationidentifier \ -Dversion=0.1.0 \ -Dpackage=**eu.wdaqua.qanary.realnamerelationidentifier** \ -Dclassname=**RealNameRelationIdentifier** \ -DinteractiveMode=false
* The previous step creates the component name qanary_component-realnamerelationidentifier.
* Open the Maven project in your IDE. The new component automatically appears in the list of components displayed in IDE. 
![](https://github.com/WDAqua/Qanary/blob/kulsingh-images/toolbar.JPG)

