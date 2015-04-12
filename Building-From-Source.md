PrimeFaces uses maven as the build tool. There's a custom maven plugin to generate jsf artifacts. To begin you might need to check out and build PrimeFaces maven-jsf-plugin in case the version used is not available in Prime Repository.

`svn checkout http://primefaces.googlecode.com/svn/maven/trunk/maven-jsf-plugin/ build`

cd to the build and do a maven install

`cd build`

`mvn install`

Next thing to do is to build PrimeFaces itself, clone the code with git, cd to the primefaces folder and run maven build.

`cd primefaces`

`mvn install`

**Component Development**
PrimeFaces JSF plugin generates the necessary artifacts including component sources, faces-config.xml, and facelets taglib. Component developers only need to implement the Renderer classes of the components. Component metadata files are defined under src/main/resources-maven-jsf folder.