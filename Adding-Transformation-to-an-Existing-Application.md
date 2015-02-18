
## Maven Configuration
In order to test/run your project, you will need to add a dependency on the camel-dozer component to your application pom.xml.  This component is new for Camel 2.15, which has not been released yet.  You will need to use a SNAPSHOT version of the dependency until Camel 2.15 is released.

Add the following dependency to your project's pom.xml:
```xml
<dependency>
  <groupId>org.apache.camel</groupId>
  <artifactId>camel-dozer</artifactId>
  <version>2.15-SNAPSHOT</version>
</dependency>
```

## Blueprint Configuration
If you are deploying to Karaf, you'll need to add a dependency on any transformation features used by your application.  At a minimum, this would include ``camel-dozer``, but you will also need to add any data formats used by your transformations.  Here's an example:
```xml
<features>
  <feature name="map-3" version="1.0.0-SNAPSHOT" resolver="(obr)">
    <feature version="2.15-SNAPSHOT">camel-core</feature>
    <feature version="2.15-SNAPSHOT">camel-dozer</feature>
    <feature version="2.15-SNAPSHOT">camel-jaxb</feature>
    <feature version="2.15-SNAPSHOT">camel-jackson</feature>
    <bundle>mvn:org.jboss.mapper.examples/map-3/1.0.0-SNAPSHOT</bundle>
  </feature>
</features>
```