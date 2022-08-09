# Fetching Images from the official Qanary repository on Docker Hub

Up-to-date Docker images for Qanary components and the pipeline (reference) implementation are
published on the official Qanary repository on [Docker Hub](https://hub.docker.com).

*Note*: Always use the actual version tag when fetching Qanary component images. 
Pulling an image with `latest` will currently not work.

Example:
* Use `docker pull qanary/qanary-pipeline:3.0.0` to pull the image for Qanary pipeline version 3.0.0
* Use `docker pull qanary/ld-shuyo:4.0.0`to pull the image for Qanary component LD-Shuyo version 4.0.0

# Building Docker images using Maven

By default, building the Maven project will also create a Docker image for the Qanary component 
and pipeline implementation. The corresponding image name and tag are displayed at the end of 
the build process. 

# Building Docker images manually

Components built using the [Qanary Maven Archetype](https://github.com/WDAqua/Qanary/tree/master/qanary_component-archetype) come with a predefined Dockerfile.

```dockerfile
FROM openjdk:11

# Add the service itself
ARG JAR_FILE
ADD target/${JAR_FILE} /qanary-service.jar

ENTRYPOINT ["java", "-jar", "/qanary-service.jar"]
```

When building the image manually with the given Dockerfile 
(c.f. [Dockerfile documentation](https://docs.docker.com/engine/reference/builder/)) 
you will have to pass the location of the `.jar` file as build parameter.

Example: 
* Use `docker build --build-arg JAR_FILE=qa.pipeline-3.0.0.jar -t qanary-pipeline:3.0.0 .`  
  in the directory Qanary/qanary_pipeline-template/ to build the Docker image for Qanary 
  pipeline version 3.0.0

# Pushing Docker to Dockerhub

To publish created Docker images to a personal repository on Dockerhub
you will need to rename the created image, s.t. it contains the name of the 
repository: 

For example, official images for the Qanary framework and components are published on the
`qanary` repository: `qanary/qanary-pipeline:latest`

To automatically generate this image name when building the Docker image with Maven, 
set the `docker.image.prefix` in the components `pom.xml` accordingly:

```xml
  <properties>
      ...
      <docker.image.prefix>YOUR_REPOSITORY</docker.image.prefix>
      <docker.image.name>YOUR_COMPONENT_NAME</docker.image.name>
      ...
  </properties>
```

Alternatively you can rename created images manually with `docker image tag`.

Then push the image to Dockerhub: `docker push <image>`
