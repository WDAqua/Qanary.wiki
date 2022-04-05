This will give you a general overview over how to configure a Qanary service 
(pipeline or components) that are running in Docker containers. 

For more detailed instructions on specific properties, as well as networking, please
see further resources at the end of this page.

# tl;dr

Use environment variables to set or override properties. 

# Syntax

TODO: consider using an existing component (like Shuyo)

For both the Qanary pipeline as well as components, configuration properties are
defined in a `local.properties` file as key-value pairs: `property.name=value`.

To override the default values set in `application.properties` the use of environment variables 
is encouraged, and will be the only method used in these guides. 

Example: the value of property `server.port` is specified using the environment variable 
`SERVER_PORT`.

## Docker run

Example: Use the following command to start a service (component)
* named 'example component'
* using the Docker image 'example-component:latest'
* listening on port '5555' (on localhost)
* connecting to the Qanary pipeline instance on 'http://example.pipeline:8080'

```bash
docker run -p 5555:5555 \
-e SERVER_PORT=5555 \
-e SPRING_BOOT_ADMIN_URL=http://example.pipeline:8080 \
example-component:latest
```

## Docker-Compose

Above configurations using the standard `docker run` command can also be applied in a 
`docker-compose.yml` file

Example: Use the following yaml syntax to define a service (component) 
* named 'example component'
* using the (fake) Docker image 'example-component:latest'
* listening on port '5555' (on localhost)
* connecting to the Qanary pipeline instance on 'http://example.pipeline:8080'

```yaml
version: "3.5"
services:
  example-component:
    image: example-component:latest
	ports:
	  - "5555:5555"
	environment:
	  - "SERVER_PORT=5555"
	  - "SPRING_BOOT_ADMIN_URL=http://example.pipeline:8080"
```

# Specific Configurations

This guide is only meant to give you a general overview. Qanary components and pipeline 
implementations will require differnet parameters, based on the context. 
Especially when connecting components to a pipeline, setting the correct parameters
for networking might not be trivial. 

Please read the specific guides to learn more: 

* [How-do-I-configure-a-Qanary-component-using-Docker](./How-do-I-configure-a-Qanary-component-using-Docker?.md)
* [How-do-I-configure-a-Qanary-pipeline-using-Docker](./How-do-I-configure-a-Qanary-pipeline-using-Docker?.md)
* [How-do-I-connect-Qanary-services-usign-Docker-containers](./How-do-I-connect-Qanary-services-usign-Docker-containers?.md)
* [How-do-I-get-Docker-images-for-Qanary-components](./How-do-I-get-Docker-images-for-Qanary-components?.md)
