The Flow exporter produces a purely server side Java project. It uses Maven for building. To build the project, execute

`mvn package`

You might have to use `mvn clean` in some cases. For example, the project has been unzipped on top of a previous version. This produces a `.war` file in the `target` directory, which can be deployed to a servlet container. To run the project locally execute:

`mvn jetty:run`

The project becomes accessible at `localhost:8080`. 