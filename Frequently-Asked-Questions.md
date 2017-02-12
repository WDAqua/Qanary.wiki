## Q: While starting a component I received an error message. How can I solve it?
I developed a component, while starting it the following error message is printed.
```
Running with Spring Boot v1.3.3.RELEASE, Spring v4.2.5.RELEASE
2017-02-10 20:50:36.978  INFO 8217 --- [           main] e.w.qanary.geospatialsearch.Application  : No active profile set, falling back to default profiles: default
2017-02-10 20:50:42.541  INFO 8217 --- [           main] e.w.q.component.QanaryServiceController  : qanaryComponent: eu.wdaqua.qanary.geospatialsearch.RelationDetection@84b1aae
2017-02-10 20:50:45.622  INFO 8217 --- [           main] o.s.c.support.DefaultLifecycleProcessor  : Starting beans in phase 0
2017-02-10 20:50:46.219 ERROR 8217 --- [           main] o.a.coyote.http11.Http11NioProtocol      : Failed to start end point associated with ProtocolHandler ["http-nio-5555"]
```
### A: Please check for duplicate port use.
While starting a component, it is bound to a port on your machine. If you run several components on your machine you have to ensure that all components use different ports. To check this at a (Linux) shell you can use the following command to check the currently used ports (execute in your main Qanary development directory): 
```
grep -R --exclude-dir="target" "server\.port=" | sort
```

## Q: How can I skip building the Docker image?
Building the Docker instances of the Qanary components takes some time and disk space. Can I skip the creation of the Docker images?

### A: Skip the Docker instances with the Maven parameter `-DskipDockerBuild`.
While building the Qanary components with Maven you can add the switch `-DskipDockerBuild`, e.g.:
```
mvn -DskipDockerBuild package
```
You can see the effect in the output:
```
[INFO] Skipping docker build
[INFO] ------------------------------------------------------------------------
[INFO] BUILD SUCCESS
[INFO] ------------------------------------------------------------------------
```
Note: Only an executable JAR is created (see folder: `/<componentname>/target`).

