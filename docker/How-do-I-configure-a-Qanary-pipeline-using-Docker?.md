# tl;dr

In the simplest case you can start the Qanary pipeline and any compnents in the same 
Docker network (most likely `host`) and connect the services using default parameters only.

In more advanced use cases the host and port parameters may need to be changed. 

This Guide will go over different configurations that might be necessary for the pipeline.

# Recommended Properties to be configured

There are several properties which might be configured, depending on the context:

- `server.port`: the port on which the pipeline will be available 

If a Stardog triplestore is used, then the following properties need to be defined:

- `stardog.url`
- `stardog.username`
- `stardog.password`

Note: You may implement your own triplestore connector that requires different properties.

Note: If you cannot define your own triplestore this way and no other option is available, 
then use the parameter `qanary.triplestore` as a fallback.

SSL settings can be configured using the following properties:

- `server.ssl.enabled`: (boolean) enable SSL
- `server.ssl.key-store`: the path to the key store containing the certificate, e.g. classpath:keystore.p12
- `server.ssl.key-store-password`: the password used to access the key store
- `server.ssl.key-store-type`: the type of key store (JKS or PKCS12)

Note: You can find more information about enabling SSL in this guide: ...

To override the default values set in `application.properties` the use of environment variables is encouraged.
This is further described in this guide: [How do I configure Qanary services using Docker containers](./How-do-I-configure-Qanary-services-using-Docker-containers?.md)

## Configurations for Networking

Usually docker containers are self-contained. To access an application running on port `8080`
*inside* a container, you need to map this port to one on your local machine
with `-p <machine>:<container>` so that it can be reached from *outside*.

Alternatively, you may run the service insde the Docker network `host` which automatically 
publishes the service on a host port matching the internal port. In that case you need to 
override the default value for `server.port` to change which port your Qanary pipeline 
will be available at!

Example: 
* the pipeline is listening on port `8080` (default, as specified by property `server.port`) 
*inside the docker container*, 
* it needs to be available on `http://localhost:8000` on the Internet
* you have two options:
    1. map the internal port `8080` to your machine port `8000` with 
       `docker run -p 8000:8080 qanary-pipeline:latest` 
       OR
    2. change the `server.port` to `8000` and run the pipeline in the `host` network with
       `docker run -e SERVER_PORT=8000 --net host qanary-pipeline:latest`

Note: In order for `localhost` to be available for networking between components and the
pipeline, both need to be started in the same Docker network. 
You can read more in this guide: [How-do-I-configure-a-Qanary-component-using-Docker?](./How-do-I-configure-a-Qanary-component-using-Docker?.md)

## Docker-compose

The configurations shown above using the standard `docker run` command can easily be applied in a `docker-compose.yml` file.
To start an instance of the latest Qanary pipeline that is listening on port 
`8000` and is connecting to a triplestore endpoint at `http://localhost:5820` 
the configuration could look like this:

```yaml
version: "3.5"
  services:

    pipeline:
      image: qanary/qanary-pipeline:latest
      environment:
        - "STARDOG_URL=http://localhost:5820/"
        - "STARDOG_USERNAME=admin"
        - "STARDOG_PASSWORD=admin"
      ports:
        - "8000:8080"
```

Note: If pipeline and components are started on the `host` network, you might define a pipeline
similar to this example:

```yaml
version: "3.5"
  services:

	pipeline:
      image: qanary/qanary-pipeline:latest
      environment:
        - "SERVER_PORT=8000"
        - "STARDOG_URL=http://localhost:5820/"
        - "STARDOG_USERNAME=admin"
        - "STARDOG_PASSWORD=admin"
      network_mode: host
```
