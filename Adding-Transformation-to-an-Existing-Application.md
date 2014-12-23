## Important Notes
The Data Mapper tooling is brand new and evolving quickly; here are some things to keep in mind when using the tooling with an existing project:
* Assumes a Maven project and that standard Maven directory layout is used.
* Only works with applications using a Spring Camel Context and requires that configuration to be present in META-INF/spring/camel-context.xml.  No Blueprint support at this time.
* There are no feature definitions for the camel-transform component at this point, so if you plan to deploy the application then you will need to make sure the camel-transform component is installed in your target runtime.

##Configuring Your Project
In order to test/run your project, you will need to add a dependency on the camel-transform component in the data-mapper project.  This component is not published to a public Maven repository yet, so you will need to [build it locally](https://github.com/fabric8io/data-mapper/wiki/Building-The-Project).  Add the following dependency to your project's pom.xml:
```xml
<dependency>
  <groupId>org.jboss.mapper</groupId>
  <artifactId>camel-transform</artifactId>
  <version>${project.version}</version>
</dependency>
```