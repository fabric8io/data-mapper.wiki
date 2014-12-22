## Prerequisites
* Eclipse or JBDS Installed.  We recommend [JBoss Developer Studio 8](http://tools.jboss.org/downloads/).
* JBoss Fuse Tooling Apache Camel Editor feature installed in your IDE.  If not present already, this feature is available from the [JBTIS Update Site](http://download.jboss.org/jbosstools/updates/development/luna/integration-stack/).

## Installing Data Transformation Tooling
Data Transformation tooling is currently distributed as an offline site assembly archive.  Follow these steps to install the tooling into your IDE:

1. Download the [milestone 2 tooling archive](https://hudson.jboss.org/hudson/job/Data-Mapper/24/artifact/tools/eclipse/site/target/site_assembly.zip) from our m2 release build.
2. Within Eclipse select the "Install New Software ..." menu action and 
    1. Click the "Add ..." button.
    2. Click on "Archive ..." and select the location of the zip you downloaded in step 1, followed by "OK".
    3. Select _Data Mapper Eclipse Feature_ in the resulting list of features.  Click on "Next >" and complete the wizard.



