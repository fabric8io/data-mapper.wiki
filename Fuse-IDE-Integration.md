###Basic Use Cases
- Generate Java model from [XSD, XML, JSON Schema, JSON]
- Create new Dozer mapping
- Configure marshalling and unmarshalling for source and target types
- Create end-to-end transformation (aggregate operation comprised of the three use cases above)
- Define mappings using visual representation of source and target models
- Test a transformation

###Configuration Points
- Data formats (camel-context.xml)
- Dozer configuration for Camel (camel-context.xml)
- Transformation endpoint/route (camel-context.xml)
- Dozer mapping definition (dozerBeanMapping.xml)

_NOTE: file names given above are only examples; actual config files can have different names and there can be multiple instances of a given configuration (e.g. multiple dozer mapping files)._

###Integration Points
- Trigger 'new transformation' wizard when adding a transform endpoint to the canvas
- Transformation component/endpoint
- Transform management view which shows a list of transformations in a project and allows for update/delete
- Custom configuration page for transformations
- Configuration of data formats defined external to a route (inside Camel context)
- Debugging stages of transformation (marshal, map, unrmashal)