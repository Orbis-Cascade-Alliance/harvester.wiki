# Documentation

This is the documentation wiki for the Orbis Cascade Harvester application. The Harvester is designed to read OAI-PMH feeds and extract metadata associated with ARKs in the NWDA Researcher finding aid collection, transform the OAI Dublin Core into RDF conforming to the DPLA data model, and post the data into an RDF triplestore for access.

## Deployment
The application can be deployed on any platform, but a stable Linux server distribution with a well-maintained package manager is recommended. Since the Harvester test server is Ubuntu 14.04 LTS, the following instructions are specific to deploying in Ubuntu, but the steps apply generally to any platform capable of running the Apache Tomcat servlet container.

1. [Installing Tomcat](https://github.com/Orbis-Cascade-Alliance/harvester/wiki/Installing-Tomcat)
2. [Deploying Orbeon](https://github.com/Orbis-Cascade-Alliance/harvester/wiki/Deploying-Orbeon)
3. [Deploying Fuseki](https://github.com/Orbis-Cascade-Alliance/harvester/wiki/Deploying-Fuseki)
4. [Installing Apache2 and Enabling mod_proxy](https://github.com/Orbis-Cascade-Alliance/harvester/wiki/Apache-Proxypass)
5. [Tomcat Authentication](https://github.com/Orbis-Cascade-Alliance/harvester/wiki/Tomcat-Authentication)

## Interfaces

### Administrative

### Public User Interface