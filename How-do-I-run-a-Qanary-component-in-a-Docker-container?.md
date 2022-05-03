# tl;dr

TODO: update this (it doesn't really make sense)
;
Running a Qanary component in a Docker container requires some changes to its configuration.
In a nutshell, the configuration needs to be stored in corresponding files.
Additionally, you have to take of the uses endpoints to ensure communications from within and into the Docker container.

# Required Prior Knowledge

 * [Qanary: How to create a component](https://github.com/WDAqua/Qanary/wiki)
 * [Docker basics](https://docs.docker.com/get-started/overview/)

# How to build the Docker image

Components built using the [Qanary Maven Archetype](https://github.com/WDAqua/Qanary/tree/master/qanary_component-archetype) come with a predefined Dockerfile.

```dockerfile
FROM openjdk:11

# Add the service itself
ARG JAR_FILE
ADD target/${JAR_FILE} /qanary-service.jar

ENTRYPOINT ["java", "-jar", "/qanary-service.jar"]
```

By default, building the Maven project will also create a Docker image for the component. 
When building the image manually with the given Dockerfile 
(c.f. [Dockerfile documentation](https://docs.docker.com/engine/reference/builder/)) 
you will have to pass the location of the `.jar` file as build parameter.

# How to configure the required parameters

There are two core attributes which should be configured:

- `spring.boot.admin.client.url`: the Qanary pipeline endpoint that the Qanary component connects to
- `server.port`: the port on which the Qanary component will be available inside the Docker container
- `spring.boot.admin.client.instance.service-base-url`: the address that is used to register the component at the pipeline

To override the default values set in `application.properties` the use of environment variables is encouraged.

*Remark:* The specific configurations might differ in a development or production environment.

## Development

The default Qanary pipeline endpoint to which a component connects is `http://localhost:8080`.

In order for `localhost` to be available for networking between a component and the pipeline the component needs to be started in the `host` network.
Otherwise, the pipeline will not be available on `http://localhost` inside the component's docker container.

```shell
docker run --net host qanary-pipeline:latest

docker run --net host example-component:latest
```

To avoid port conflicts when running multiple components you might have to override the component port as well:

For example, to make an example component available on port 8000 use the following command:

```shell
docker run --net host -e SERVER_PORT=8000 example-component:latest
```

## Production

To register at the Qanary pipeline endpoint a component uses the attributes `server.host` and `server.port`. Because of this the *published* port must be the same as the *exposed* port.
For example, if a Qanary component is supposed to be published on port `8000` (on the Internet) but the default port is `5555` (inside the Docker container) its `server.port` parameter has to be set to `8000`, s.t., the Qanary pipeline can contact the component from the Internet.

```shell
docker run -e SERVER_PORT=8000 -p 8000:8000 example-component:latest
```

In a production environment it might not be possible to start all components and the pipeline in one `host` network. In such a case the pipeline will not be available on `http://localhost`.
For a component to connect to the Qanary pipeline `spring.boot.admin.client.url` has to be set to the actual pipeline endpoint (host and port). Typically, that would be an IP address or public URL.

```shell
docker run -e SPRING_BOOT_ADMIN_CLIENT_URL=http://example.pipeline.com:8000 example-component:latest
```

## Docker compose

The configurations shown above using the standard `docker run` command can easily be applied in a `docker-compose.yml` file.
To start the Qanary component `example-component` that is listening on port `5000` and is connecting to the pipeline endpoint at `http://example.pipeline.com:8000` the configuration would look like this:

```yaml
version: "3.5"
  services:

    example-component:
      image: example-component:latest
      environment:
        - "SPRING_BOOT_ADMIN_CLIENT_URL=http://example.pipeline.com:8000"
        - "SERVER_PORT=5000"
        - "SPRING_BOOT_ADMIN_CLIENT_INSTANCE_SERVICE-BASE-URL=http://component.host:5000"
      ports:
        - "5000:5000"
```

# Summary

In this tutorial you have learned how to run a Qanary component as Docker container.
