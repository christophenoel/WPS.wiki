# Spacebel WPS Transactional Extension - Wiki =

The implementation is based on 52°North WPS implementation. This project implements the __Transactional WPS Extension__ [OGC 13-071r1](https://portal.opengeospatial.org/files/?artifact_id=74162) adapted to the WPS __2.0__ specification. The extension describes the DeployProcess and UndeployProcess operations and is based on 52°North WPS implementation.

A presentation video of the project is available:
 
[![Youtube Video](https://lh4.googleusercontent.com/8aIIIFl6LkBU8ffb89g9-qHbv4ZVmHwRHj5P430Pa3R7FQnIwWIBzRyiOvtXfjBJotx5h-18U3-ay6wLgui15aTbPKnjz3_aJfQgn4ytrNarBmTpB7k_XGdFdEWkOx3q5hWq1rx_)](https://youtu.be/TqAa3GtzsfM)
 
This project includes a Docker profile that allows to deploy Docker Image on a Docker host. The sample process used by the demonstrator is the LandCover Mapping application described [here](https://github.com/spacebel/WPS/wiki/2.-Our-Sample-Process:-EOC-Landcover).

Transactional WPS 2.0 schemas are provided here: [WPS 2.0 Transactional Schemas](https://raw.githubusercontent.com/spacebel/common-xml/master/52n-ogc-schema/src/main/resources/META-INF/xml/wps/t/wps.xsd). Note that it also provides an alternative implementation (using algorithms DeployProcess and UndeployProcess instead of extending the spec with new operations).