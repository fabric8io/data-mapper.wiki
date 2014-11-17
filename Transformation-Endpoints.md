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

## Implementation Notes
**Execution**

We need to trigger execution of 1-3 processors (unmarshal, convertBodyTo, marshal) when a message is sent to the transform component via a producer endpoint.  What is the best way to coordinate this internally in the component?  One way would be to create a RouteDefinition when the endpoint is created which contains the relevant processing steps based on the endpoint configuration.  When the endpoint is invoked, we would simply call that route.  I'm sure there's a fancier/cleaner way of handling this, so please suggest alternatives.

**Consumer Endpoint**

Interested in thoughts on whether the transform component should support a consumer endpoint, e.g.
```
<route>
  <from uri="transform:xml2json"/>
  <unmarshal ref="jaxb"/>
  <convertBodyTo type="org.example.XYZOrder"/>
  <marshal ref="json"/>
</route>
```
From what I can see, there are a number of capabilities available with consumer endpoints that will not be possible with a producer-only endpoint approach:
* If the user wants to "fine tune" any of the transformation steps (e.g. inserting a processor between one of the steps), then they need to be able to modify the route definition.  I suppose we could add a callback of some sort that is triggered for producer endpoints and allows the user to inject some code between each step.
* With a consumer endpoint, unit testing is just a matter of using a producer template to invoke a transformation by name.  AFAICT, we can't invoke a producer endpoint directly from the test framework, so we'll need to either copy the endpoint config into the test itself or devise a test framework extension which can find a transform endpoint by its id and invoke it directly.
* If a transformation is invoked from multiple routes, then the producer endpoint configuration needs to be copied or externalized (e.g. stashed in a property).  Both of those options are not ideal from a usability standpoint, IMO.
* It seems like there's better existing support in the IDE for debugging routes than for a single endpoint.  It's quite possible we will have transform-specific debugging support in the tooling at some point, but that's down the road and we should try to make use of any existing support we can right now.

