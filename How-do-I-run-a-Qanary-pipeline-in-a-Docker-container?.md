# (draft) How to run a Qanary Pipeline in a Docker Container 


#  Related Resources 

* [compont docker](the link)
* [Docker basics](https://docs.docker.com/get-started/overview/)

# How to build the Docker image

The Qanary Pipeline template includes a predefined Dockerfile.

```dockerfile
TODO: add
```

By default, buildin the Maven project will also crate a Docker image for the pipeline template.
When building the image manually with the given Dockerfile 
(c.f. [Dockerfile documentation](https://docs.docker.com/engine/reference/builder/))
you will have to pass the location of the `.jar` file as build parameter.

`TODO: example`

# How to configure the Pipeline

There are multiple properties that may be configured. To set their values when running the 
pipeline in a Docker container the use of environment variables is encouraged.

Example: the value of property `server.port` is specified using the environment variable `SERVER_PORT`.

- `server.port`: the port on which the pipeline will be available 

If a Stardog triplestore is used, then the following properties need to be defined:

- `STARDOG.URL`
- `STARDOG.USERNAME`
- `STARDOG.PASSWORD`

Note: you may implement your own triplestore connector that requires different properties.

SSL settings can be configured using the following properties:

- `server.ssl.enabled`: (boolean) enable SSL
- `server.ssl.key-store`: the path to the key store containing the certificate, e.g. classpath:keystore.p12
- `server.ssl.key-store-password`: the password used to access the key store
- `server.ssl.key-store-type`: the type of key store (JKS or PKCS12)

(link to ssl wiki entry)


...network

Usually docker containers are self-contained. To access an application running on port `8080`
*inside* a container, you need to map this port to one on your local machine
with `-p <machine>:<container>` so that it can be reached from *outside*.

Example: 
* the pipeline is listening on port `8080` (default, as specified by property `server.port`) 
*inside the docker container*, 
* it needs to be available on `http://localhost:8000`
* you have two options:
    1. map the internal port `8080` to your machine port `8000` with 
       `docker run -p 8000:8080 qanary-pipeline:latest` 
       OR
    2. change the `server.port` to `8000` and run the pipeline in the `host` network with
       `docker run -e SERVER_PORT=8000 --net host qanary-pipeline:latest`

Options in docker-compose:
tbd

(also needs to be added to component documentation)

## Docker run 

Simply specify environment variables when running a Docker container with 
`docker run --net host -e SERVER_PORT=8000 -e STARDOG_URL=http://localhost:5820/ -e STARDOG_USERNAME=admin
-e STARDOG_PASSWORD=admin qanary/qanary-pipeline:latest`.

(example with -p 8080:8000?)


## Docker-Compose

```yaml
version: "3.5"
  services:
    pipeline:
      image: qanary/qanary-pipeline:latest
      environment:
        - "SERVER_PORT=2470"
        - "STARDOG.URL=http://localhost:5820/"
        - "STARDOG.USERNAME=admin"
        - "STARDOG.PASSWORD=admin"
```






If the pipeline is started in the `host` network, then port mappings will be ignored. 
In that case, the instance will be listening on the port specified for `server.port`. 

Note: Make sure this port is within the range available for deployment!


# Summary

In this tutorial you have learned how to run the Qanary Pipeline template as Docker container.


