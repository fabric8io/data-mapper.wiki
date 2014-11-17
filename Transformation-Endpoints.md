## Transformation in Camel
Transformation from any type to any other type is possible in Camel using a combination of the following steps:
* _Unmarshalling_ from a native format to a Java object
* _Mapping_ from one Java object to another Java object
* _Marshalling_ from a Java object into a native format

As an example, the following Camel route defines a transformation from XML to JSON:
```
<route>
  <from uri="direct:xml2json"/>
  <unmarshal ref="jaxb"/>
  <convertBodyTo type="org.example.XYZOrder"/>
  <marshal ref="json"/>
</route>
```

This approach is very flexible, but can be a bit low-level for users that view transformation from one type to another as a single processing step vs. multiple, related processing steps.  This page describes a new Camel transformation component which allows users to define and configure data transformation as single processing step.

##Transformation Component
The transformation component provides endpoints which can be configured to perform data transformation, including marshalling, unmarshalling, and mapping.  

**URI format**
```
transform:tranform-id[?options]
```

**Options**

Name | Description
---- | -----------
unmarshaller | id of a Camel data-format which configures unmarshalling of a native format to a Java object
marshaller | id of a Camel data-format which configures marshalling of a Java object to a native format
mapTo | fully-qualified name of the target model class

### Producer Endpoints
Invoking the transformation component using a producer endpoint allows for one-line definition of data transformation.  The following example demonstrates how a producer endpoint could be used to perform transformation from XML to JSON within a route:
```
<camelContext xmlns="http://camel.apache.org/schema/spring">
  <dataFormats>
    <json id="json" library="Jackson"/>
    <jaxb id="jaxb" contextPath="org.example"/>
  </dataFormats>
  <route>
    <from uri="file:input?fileName=abc-order.xml"/>
    <to uri="transform:xmlToJson?unmarshaller=jaxb&mapTo=org.example.XYZOrder&marshaller=json"/>
    <to uri="file:output?fileName=xyz-order.json"/>
  </route>
</camelContext>
```