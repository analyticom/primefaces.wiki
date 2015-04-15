PrimeFaces uses maven as the build tool. There's a custom maven plugin to generate jsf artifacts. To begin you might need to check out and build PrimeFaces maven-jsf-plugin in case the version used is not available in Prime Repository. 

### Build and Install maven-jsf-plugin 
If you already have maven-jsf-plugin in your local maven repository you can skip this step.

`git clone https://github.com/primefaces/maven-jsf-plugin.git`

cd to the maven-jsf-plugin directory

`cd maven-jsf-plugin`

Default clone points to master branch 1.3.3-SNAPSHOT, current project build require version 1.3.2, get it from tags. Fetch all tags to local and check out to 1.3.2 tag.

`git fetch --tags`

`git checkout tags/1_3_2`

`mvn clean install`

### Building Primefaces 
Next thing to do is to build PrimeFaces itself, clone the code with git, cd to the primefaces folder and run maven build.
`git clone https://github.com/primefaces/primefaces.git`

`cd primefaces`

`mvn clean install`

**Component Development**
PrimeFaces JSF plugin generates the necessary artifacts including component sources, faces-config.xml, and facelets taglib. Component developers only need to implement the Renderer classes of the components. Component metadata files are defined under src/main/resources-maven-jsf folder.