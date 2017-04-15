This page describes how to set-up a default Question Answering system using the built-in functionalities of the [Qanary reference implementation of a Question Answering pipeline](/WDAqua/Qanary/tree/master/qanary_pipeline-template). Nevertheless, one always might create or use a better suiting front end on top of the offered APIs (e.g., [Trill](https://github.com/WDAqua/Trill)).

# Preparation
* clone the Qanary reference implementation from Github
```
git clone https://github.com/WDAqua/Qanary
```
* Start your preferred triplestore
  * Note: The [Stardog triplestore](http://stardog.com/) works fine for the requirements of Qanary.
* Implement your components, e.g., while [using the Qanary Maven archetype](/WDAqua/Qanary/wiki/How-do-I-integrate-a-new-component-in-Qanary%3F)
* start your components

# Define a default Question Answering system
The [reference implementation of Qanary](/WDAqua/Qanary) already provides a mechanism for establishing a default Question Answering pipeline. The configuration of such a pipeline is possible using [standard Java or Spring Boot mechanisms](/WDAqua/Qanary/wiki/Configuration-Parameters-of-a-Qanary-Pipeline#note).
## Example
Define a Qanary Question Answering pipeline with two components (named `First` and `Second`), overwrite the default server port with ```9999```, and a particular triplestore endpoint at the University of Saint-Etienne (France).
```
java -jar qa.pipeline-X.Y.Z.jar -Dspring.application.json='{"qanary.components":"First,Second", "server.port":"9999", "qanary.triplestore":"http://admin:admin@wdaqua-endpoint.univ-st-etienne.fr/qanary/query"}'
```

# Qanary Basic Question Answering Front End
The [Qanary reference implementation of a Question Answering pipeline](/WDAqua/Qanary/tree/master/qanary_pipeline-template) provides a basic embedded user interface. By default, it is exposed at http://localhost:8080/qa


