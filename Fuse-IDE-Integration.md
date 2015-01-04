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
- Transformation endpoints (camel-context.xml)
- Dozer mapping definitions (dozerBeanMapping.xml)

_NOTE: file names given above are only examples; actual config files can have different names and there can be multiple instances of a given configuration (e.g. multiple dozer mapping files)._

###Integration Points
- Add a specific endpoint for data transformation to the Fuse IDE palette.  I’m guessing this would go in the “Transformation” drawer and could be called “Data Transformation” or “Data Mapping”.
- When a data transformation endpoint is dragged onto the canvas, we need to launch a wizard when it’s dropped to configure the camel-transform endpoint and some ancillary configuration in the camel context.  Ideally, this is done when the endpoint is dropped and it’s not something the user has to discover on the endpoint’s property page.
- Allow for extensions to the default endpoint property page to allow for more sophisticated inputs (e.g. pre-populated drop-down inputs).  We would use this in a scenario where the user wants to update an existing data transformation endpoint.
- Create a “view” for data transformation within the editor which included details on:
    - Data formats defined in the application
    - camel-transform endpoints defined in the application
    - Dozer mappings included in an application
- Make data formats defined directly in the camel context (under <dataFormats>) visible and configurable within the editor.
- Include endpoints by id within the endpoints drawer - right now, an endpoint defined in the camel context (via <endpoint>) are actually expanded to the full URI within the endpoint drawer and the full endpoint URI is used if it’s dragged on the canvas vs. a ref to the id (IOW, it’s by value today instead of by reference).
- On the generic endpoint property page, provide an input that accepts a ref with pre-populated choices in addition to the existing URI input.  User can choose one or the other.
- Support creating a unit test for an endpoint defined via `<endpoint>`. I have some code that does this for camel-transform endpoints today that’s kinda rough - figured we might generalize this to apply to all endpoints.