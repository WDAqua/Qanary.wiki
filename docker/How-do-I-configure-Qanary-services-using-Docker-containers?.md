# l...

For both the Qanary pipeline as well as components, configuration properties are
defined in a `local.properties` file, following the style (syntax) `property.name=value`.

To override the default values set in `application.properties` the use of environment variables 
is encouraged.

Example: the value of property `server.port` is specified using the environment variable 
`SERVER_PORT`.

Depending on how you start the services, there are different ways how to set these environment 
variables (TODO: this is technically not quite correct...)

## Docker run

TODO: add a docker run overview and link to dox

Example: Use the following command to start a service (component)
* named 'example component'
* using the (fake) Docker image 'example-component:latest'
* listening on port '5555' (on localhost)
* connecting to the Qanary pipeline instance on 'http://example.pipeline:8080'

```bash
docker run -p 5555:5555 \
-e SERVER_PORT=5555 \
-e SPRING_BOOT_ADMIN_URL=http://example.pipeline:8080 \
example-component:latest
```

## Docker-Compose

TODO: add docker-compose overview and link to dox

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

(especially networking...)

TODO: write and link
(configurable values, ways to do it)
* [How do I configure the Qanary pipeline?]()
* [How do I configure Qanary components?]()
