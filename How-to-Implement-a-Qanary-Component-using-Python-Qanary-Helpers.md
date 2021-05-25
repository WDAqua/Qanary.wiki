[Qanary](https://github.com/WDAqua/Qanary) is a methodology following the idea of a lean architecture of Question Answering systems and easy reuse of Question Answering services (c.f., see [the publication](https://doi.org/10.1007/978-3-319-34129-3_38) for details). We call these services Qanary components (see [this repository](https://github.com/WDAqua/Qanary-question-answering-components) for a collection of freely available components).

Note, that you have to split your Question Answering system into separated components representing the steps of the process you would like to perform. Typically, each component is located within one folder.

# Steps

## Step 1: Preparation

We will use the [Python package `qanary_helpers`](https://pypi.org/project/qanary-helpers/) which is a great contribution of [Aleksandr Perevalov](https://github.com/Perevalov) to ease the implementation of custom Qanary components.

Install `qanary_helpers` library via:
```
pip install qanary-helpers
```

## Step 2: Create the required files

Create a basic component file structure:

**a)** Create a directory for your component `my_component` and change your working directory to it.

**b)** Create config file `app.conf` and specify the configuration parameters.

```ini
[ServiceConfiguration]
# the URL of the Spring Boot Admin server endpoint (e.g., http://localhost:8080)
# if you want to use our free Qanary admin server, use http://webengineering.ins.hs-anhalt.de:43740
# Spring Boot Admin server credentials (by default: admin, admin)
springbootadminserveruser = admin
springbootadminserverpassword = admin
# the name of your service (e.g., my service)
servicename = my_component
# the port (integer) of your service (e.g., 5000)
# the host of your service (e.g., http://127.0.0.1)
servicehost = http://127.0.0.1
# a description of your service functionality 
servicedescription = My component description
# version of component
serviceversion = 0.1.0
# deprecated
springbootadminserverurl = deprecated
serviceport = deprecated
```

**c)** Create a file with the component's implementation `my_component.py` (pay attention to the TODO comments):
```python
from flask import Blueprint, jsonify, request
from qanary_helpers.configuration import Configuration
from qanary_helpers.qanary_queries import get_text_question_in_graph, insert_into_triplestore
import requests
import json
import logging

logging.basicConfig(format='%(asctime)s - %(message)s', level=logging.INFO)
my_component = Blueprint('my_component', __name__, template_folder='templates') # TODO: give a name to your blueprint
configfile = "app.conf"

configuration = Configuration(configfile, [
    'servicename',
    'serviceversion'
])

@my_component.route("/annotatequestion", methods=['POST']) # TODO: change my_component in the decorator if you have changed the blueprint's name
def qanary_service():
    """providing this POST endpoint is required for any Qanary service"""

    # this is the endpoint of the Qanary triplestore, where any information about the currenty user input is stored
    triplestore_endpoint = request.json["values"]["urn:qanary#endpoint"] 
    # the name of the graph in the Qanary triplestore where you should retrieve information via SELECT queries
    triplestore_ingraph = request.json["values"]["urn:qanary#inGraph"]
    # the name of the graph in the Qanary triplestore where you should insert information via INSERT/UPDATE queries
    triplestore_outgraph = request.json["values"]["urn:qanary#outGraph"]

    logging.info(
        "endpoint: %s, inGraph: %s, outGraph: %s" % (triplestore_endpoint, triplestore_ingraph, triplestore_outgraph))

    text = get_text_question_in_graph(triplestore_endpoint=triplestore_endpoint, graph=triplestore_ingraph)[0]['text']

    logging.info(f'Question Text: {text}')

    # TODO: implement your logic here
    # TODO: you don't have to put all implementation in this method. You can split your implementation into separate modules and call them from this method

    SPARQLquery = """
                    PREFIX qa: <http://www.wdaqua.eu/qa#>
                    PREFIX oa: <http://www.w3.org/ns/openannotation/core/>
                    PREFIX dbo: <http://dbpedia.org/ontology/>
                    INSERT {{
                    GRAPH <{uuid}> {{
                        # TODO: implement your annotation here
                        ?a oa:annotatedBy <urn:qanary:{app_name}> .
                        ?a oa:annotatedAt ?time .
                        }}
                    }}
                    WHERE {{
                        BIND (IRI(str(RAND())) AS ?a) .
                        BIND (now() as ?time) 
                    }}
                """.format(
        uuid=triplestore_ingraph,
        app_name="{0}:{1}:Python".format(configuration.servicename, configuration.serviceversion)
    )  # building SPARQL query

    logging.info(f'SPARQL: {SPARQLquery}')

    insert_into_triplestore(triplestore_endpoint, triplestore_ingraph,
                            SPARQLquery)  # inserting new data to the triplestore

    return jsonify(request.get_json())


@my_component.route("/", methods=['GET']) # TODO: change my_component in the decorator if you have changed the blueprint's name
def index():
    """an example GET endpoint returning 'hello world' (String)"""

    logging.info("host_url: %s" % (request.host_url,))
    return "Hi! \n This is My Component."
```

**d)** Create a file for the Web service implementation `app.py` (pay attention to the TODO comments):
```python
import logging
import sys
import signal
import argparse
from flask import Flask, render_template
from datetime import datetime

from qanary_helpers.configuration import Configuration
from qanary_helpers.registration import Registration
from qanary_helpers.registrator import Registrator
from my_component import my_component # TODO: change it whenever you change the name of the previous file

# default config file (use -c parameter on command line specify a custom config file)
configfile = "app.conf"

# endpoint for Web page containing information about the service
aboutendpoint = "/about"

# endpoint for health information of the service required for Spring Boot Admin server callback
healthendpoint = "/health"

# initialize Flask app and add the externalized service information
app = Flask(__name__)
app.register_blueprint(my_component)

# holds the configuration
configuration = None


@app.route(healthendpoint, methods=['GET'])
def health():
    """required health endpoint for callback of Spring Boot Admin server"""
    return "alive"


@app.route(aboutendpoint)
def about():
    """optional endpoint for serving a web page with information about the web service"""
    return render_template("about.html", configuration=configuration)


if __name__ == "__main__":
    logging.basicConfig(format='%(asctime)s - %(message)s', level=logging.INFO)

    # allow configuration of the configfile via command line parameters
    argparser = argparse.ArgumentParser(
        description='You might provide a configuration file, otherwise "%s" is used.' % (configfile))
    argparser.add_argument('-c', '--configfile', action='store', dest='configfile', default=configfile,
                           help='overwrite the default configfile "%s"' % (configfile))
    configfile = argparser.parse_args().configfile
    configuration = Configuration(configfile, [
        'springbootadminserveruser',
        'springbootadminserverpassword',
        'servicehost',
        'servicename',
        'servicedescription',
        'serviceversion'
    ])

    # read environment variables
    configuration.springbootadminserverurl = os.environ['SPRING_BOOT_ADMIN_URL']
    configuration.serviceport = os.environ['SERVER_PORT']

    try:
        configuration.serviceport = int(configuration.serviceport)  # ensure an int value for the server port
    except Exception as e:
        logging.error(
            "in configfile '%s': serviceport '%s' is not valid (%s)" % (configfile, configuration.serviceport, e))

    # define metadata that will be shown in the Spring Boot Admin server UI
    metadata = {
        "start": datetime.now().strftime("%Y-%m-%d %H:%M:%S"),
        "description": configuration.servicedescription,
        "about": "%s:%d%s" % (configuration.servicehost, configuration.serviceport, aboutendpoint),
        "written in": "Python"
    }

    # initialize the registation object, to be send to the Spring Boot Admin server
    myRegistration = Registration(
        name=configuration.servicename,
        # TODO: if you are running with ngrok, change configuraiton.serviceport to 80
        serviceUrl="%s:%d" % (configuration.servicehost, configuration.serviceport), 
        # TODO: if you are running with ngrok, change configuraiton.serviceport to 80
        healthUrl="%s:%d%s" % (configuration.servicehost, configuration.serviceport, healthendpoint), 
        metadata=metadata
    )

    # start a thread that will contact iteratively the Spring Boot Admin server
    registratorThread = Registrator(
        configuration.springbootadminserverurl,
        configuration.springbootadminserveruser,
        configuration.springbootadminserverpassword,
        myRegistration
    )
    registratorThread.start()

    def handler(*args):
        logging.info('CTRL-C pressed, Stopping Registration Thread...')
        registratorThread.quit_flag = True
        registratorThread.join()
        sys.exit(0)

    signal.signal(signal.SIGINT, handler)

    # start the web service
    app.run(debug=True, port=configuration.serviceport)
```

## Step 3: Run the application

Run the application file `app.py` via `python app.py` and go to the admin panel (e.g., http://webengineering.ins.hs-anhalt.de:43740/#/applications) to see your component's status.



## Examples

Please see also the following example for a real-world Qanary component driven by `qanary_helpers`: https://github.com/WDAqua/Qanary-question-answering-components/tree/master/qanary_component-Python-QC-EAT-classifier
