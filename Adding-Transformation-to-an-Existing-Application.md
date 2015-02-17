
##Configuring Your Project
In order to test/run your project, you will need to add a dependency on the camel-dozer component to your application pom.xml.  This component is new for Camel 2.15, which has not been released yet.  You will need to use a SNAPSHOT version of the dependency until Camel 2.15 is released.

Add the following dependency to your project's pom.xml:
```xml
<dependency>
  <groupId>org.apache.camel</groupId>
  <artifactId>camel-dozer</artifactId>
  <version>2.15-SNAPSHOT</version>
</dependency>
```