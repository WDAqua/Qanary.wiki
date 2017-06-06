This page illustrates step by step procedure of integrating a new component into Qanary architecture.

To illustrate rapid engineering of QA Systems using Qanary Architecture, we provide demo of the creation of a component for answering the question **“What is the real name of Batman?”**, i.e., a component that identifies relation present in input question. For instance, in the mentioned question, the component identifies _dbp:alterEgo_ as relation, i.e., a DBpedia property. The component can be integrated in Qanary ecosystem by wrapping the functionality into a Qanary component and to create Qanary QA system following this step by step procedure:
* Checkout the Qanary project from Github:
```
git clone https://github.com/WDAqua/Qanary
```
* In project sub-folder qanary-component-archetype build and install the Maven archetype qa.qanarycomponent-archetype for creating new Qanary components in our local Maven repository:
```
mvn install
```
Note: To skip the Docker image creation you can use ``mvn -DskipDockerBuild install``
* To create a new Qanary component, execute the following command in the project root folder: 
```
mvn archetype:generate \
       -DarchetypeGroupId=eu.wdaqua.qanary.component \
       -DarchetypeArtifactId=qa.qanarycomponent-archetype \
       -DarchetypeVersion=0.1.0 \
       -DgroupId=eu.wdaqua.qanary.component \
       -DartifactId=qa.qanary_component-MyComponent \
       -Dversion=0.0.1 \
       -Dpackage=eu.wdaqua.qanary.realnamerelationidentifier \
       -Dclassname=RealNameRelationIdentifier \
       -DinteractiveMode=false
```
* The previous step creates the component name qanary_component-realnamerelationidentifier.
* Open the Maven project in your IDE. The new component automatically appears in the list of components displayed in your IDE. The screenshot shows the representation in Eclipse: 

![](https://github.com/WDAqua/Qanary/blob/kulsingh-images/toolbar.JPG)

* The component is already completely runnable. However, the component body is not implemented.
```
import java.net.URLEncoder;
import java.util.ArrayList;

@Component
publi class RealNameRelationIdentifier extends QanaryComponent {
	private static final Logger logger = LoggerFactory.getLogger(RealNameRelationIdentifier.class);

	/**
	 * implement this method encapsulating the functionality of your Qanary
	 * component
	 */
	@Override
	public QanaryMessage process(QanaryMessage QanaryMessage) {
		

		try
		{
			long startTime = System.currentTimeMillis();
            logger.info("process: {}", QanaryMessage);
```

* Add the SPARQL SELECT query to the component body to retrieve the textual question from the triplestore (we use Stardog).

```
 //Retrieve the uri where the question is exposed
            String sparql = "PREFIX qa:<http://www.wdaqua.eu/qa#> "
                    + "SELECT ?questionuri "
                    + "FROM <" + namedGraph + "> "
                    + "WHERE {?questionuri a qa:Question}";
            ResultSet result = selectTripleStore(sparql, endpoint);
            String uriQuestion = result.next().getResource("questionuri").toString();
            logger.info("Uri of the question: {}", uriQuestion);
```
* Use a simple string matcher to identify the sub-string “real name of” in the textual question (mapped to dbp:alterEgo) and identify the start (l.START) and end (l.END) position of it.

* Store this information within the triplestore using a SPARQL INSERT query. The text indexes of the matcher are used as well as the DBpedia property dbp:alterEgo.

```
 for (Spot l : spots) {
                    sparql = "prefix qa: <http://www.wdaqua.eu/qa#> "
                            + "prefix oa: <http://www.w3.org/ns/openannotation/core/> "
                            + "prefix xsd: <http://www.w3.org/2001/XMLSchema#> "
                            + "prefix dbp: <http://dbpedia.org/property/> "
                            + "INSERT { "
                            + "GRAPH <" + namedGraph + "> { "
                            + "  ?a a qa:AnnotationOfRelation . "
                            + "  ?a oa:hasTarget [ "
                            + "           a    oa:SpecificResource; "
                            + "           oa:hasSource    <" + uriQuestion + ">; "
                            + "              oa:start \"" + l.START + "\"^^xsd:nonNegativeInteger ; " //
                            + "              oa:end  \"" + l.END + "\"^^xsd:nonNegativeInteger  " //
                            + "  ] ; "
                            + "     oa:hasBody dbp:alterEgo ;";
                            + "     oa:annotatedBy <http://relationidentifier.com> ; "
                            + "	    oa:AnnotatedAt ?time  "
                            + "}} "
                            + "WHERE { "
                            + "BIND (IRI(str(RAND())) AS ?a) ."
                            + "BIND (now() as ?time) "
                            + "}";
                    logger.info("Sparql query {}", sparql);
                    loadTripleStore(sparql, endpoint);
            }
```            
* Now the component is ready w.r.t. the demanded functionality.
*  Next the service composition is initialized: run the reference implementation _(java -jar qa.pipeline-0.1.0.jar)_, start the new component _(java -jar qanary_component-Realnamerelationidentifier-0.1.0.jar)_, start the Qanary component DBpedia Spotlight _(java -jar qa.DBpedia.Spotlight-NED-0.1.0.jar)_. Call the AdminServer at **http://localhost:8080** where three components are shown now.
* Execute this three component sub-workflow of the whole process - using **http://localhost:8080/startquestionansweringwithaudioquestion** - to show that the data is stored in the triplestore (use Stardog web interface at **http://localhost:5820/** to show the presence of the data in the triplestore).
![](https://github.com/WDAqua/Qanary/blob/kulsingh-images/pipeline.JPG)
* Iteratively extend the workflow to a complete QA system by adding a SPARQL query generator and SPARQL query executor. Due to the characteristics of the approach not only the mentioned question can be answered, but at least 700 other (based on the DBpedia KB).

* This conclude the integration of a newly developed component into Qanary following easy hassle free integration steps.



