## Feature List for Milestone 2
* All features supported by Forge addons are also present in native Eclipse plugin.
* Created an Eclipse feature and update site for data transformation tooling.
* Support for generating model classes from XML and JSON instance documents in addition to schema.
* New Data Mapping wizard which handles model generation behind the scenes, provides resource browsers for inputs, and auto-selects model types based on the files selected.
* A new Camel component (camel-transform) which handles transformation from any type to any other type as a single unit of work.
* Ability to delete mappings in the editor.
* A wizard for creating unit tests for specific transformation endpoints.
* Our Camel configuration code is now aware of existing Camel configuration and will only add what is needed.  Multiple transformation endpoints per project are also supported now.
* All duplicated code between Forge and Eclipse has been eliminated and placed in data-mapper-core.
   
[Complete list of all issues fixed](https://github.com/fabric8io/data-mapper/issues?q=milestone%3A%22Milestone+2%22) _(28 in total)_.

