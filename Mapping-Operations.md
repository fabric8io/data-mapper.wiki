This page contains an inventory of data transformation operations that are relevant to the mapper.

Operation Name | Status | Description
---------------|------- | ------------
**Direct assignment** | Implemented | The value of an input field is assigned to an output field without modification.
**Collection handling** | Implemented | Collection (list, set, array) mapping allows repeating sequences in the input model to be mapped to the output model.
**Constant mapping** | Not Implemented | Map a constant value to a target field.  Dozer doesn't support this directly, but we should be able to use event listener support under the covers to handle this case.
**Lookup table** | Not Implemented | The source field serves as a key for lookup of a value in a map outside the source and target models.  Dozer doesn't support this directly, but should be possible by implementing a custom converter under the covers which consults the map when mapping a field.
**Field-level mapping** | Not Implemented | The ability to manipulate data as part of the mapping process.  A common example here would be formatting a value as part of the mapping.  We can hook this into Dozer using a customer converter and exposing common higher-level functions to the end user.
**Field concatenation** | Not Implemented | Joining two or more input fields as input to a mapping to a single target field.  Not supported directly by Dozer - additional investigation needed to determine the best way to extend Dozer to handle this case.
**Conditional mapping** | Not Implemented | The ability to use runtime context within the mapping to select which mappings execute.  Supported directly by Dozer but not supported through the tooling yet.
**Indexed mapping** | Not Implemented | Assigning an instance of a field in a recurring sequence (e.g. 2nd instance in a list) to a destination field.  Supported directly by Dozer but not supported through the tooling yet.
**Expressions** | Not Implemented | Allow for expression languages to be used to control mapping source fields to target fields.  Not supported directly in Dozer.  Need to identify expression languages to support.
