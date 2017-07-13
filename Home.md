This is the documentation wiki for the Orbis Cascade Harvester application. The Harvester is designed to read OAI-PMH feeds and extract metadata associated with ARKs in the NWDA Researcher finding aid collection, transform the OAI Dublin Core into RDF conforming to the DPLA data model, and post the data into an RDF triplestore for access.

# Deployment
The application can be deployed on any platform, but a stable Linux server distribution with a well-maintained package manager is recommended. Since the Harvester test server is Ubuntu 14.04 LTS, the following instructions are specific to deploying in Ubuntu, but the steps apply generally to any platform capable of running the Apache Tomcat servlet container.

1. [Installing Tomcat](https://github.com/Orbis-Cascade-Alliance/harvester/wiki/Installing-Tomcat)
1. [Deploying Orbeon](https://github.com/Orbis-Cascade-Alliance/harvester/wiki/Deploying-Orbeon)
1. [Deploying Fuseki](https://github.com/Orbis-Cascade-Alliance/harvester/wiki/Deploying-Fuseki)
1. [Cloning and Activating the Harvester Application](https://github.com/Orbis-Cascade-Alliance/harvester/wiki/Cloning-the-Harvester-Github-Repository)
1. [Cloning the Repository Records](https://github.com/Orbis-Cascade-Alliance/harvester/wiki/Cloning-repository_records)
1. [Installing Apache2 and Enabling mod_proxy](https://github.com/Orbis-Cascade-Alliance/harvester/wiki/Apache-Proxypass)
1. [Tomcat Authentication](https://github.com/Orbis-Cascade-Alliance/harvester/wiki/Tomcat-Authentication)

## Extensions
1. To-do: Adding new repositories to the harvester

# Interfaces
The Harvester application includes a public user interface for viewing CHOs associated with a finding aid, a listing of data dumps, and a SPARQL endpoint. The backend includes administrative workflows for initiating ingestion processes and creating data dumps.

## Administrative
* [Administrative Home](https://github.com/Orbis-Cascade-Alliance/harvester/wiki/Administrative-Home)
* Importing OAI-PMH Sets
* Post-harvest Enrichment

### Ingestion Web Services
* [check](https://github.com/Orbis-Cascade-Alliance/harvester/wiki/Admin-Check)
* [getRDF](https://github.com/Orbis-Cascade-Alliance/harvester/wiki/Admin-getRDF)
* [ingest](https://github.com/Orbis-Cascade-Alliance/harvester/wiki/Admin-Ingest)

### Data Model
* [OAI-to-RDF](https://github.com/Orbis-Cascade-Alliance/harvester/wiki/Data-Model)
* [Agency RDF](https://github.com/Orbis-Cascade-Alliance/harvester/wiki/Agency-RDF)

## Public User Interface
* [Index](https://github.com/Orbis-Cascade-Alliance/harvester/wiki/Index)
* [Records](https://github.com/Orbis-Cascade-Alliance/harvester/wiki/Records)
* [Agencies](https://github.com/Orbis-Cascade-Alliance/harvester/wiki/Agencies)
* Test OAI-PMH

### Web Services
* [SPARQL Endpoint](https://github.com/Orbis-Cascade-Alliance/harvester/wiki/SPARQL-Endpoint)
* [Atom Feed](https://github.com/Orbis-Cascade-Alliance/harvester/wiki/Atom-Feed)
* [APIs](https://github.com/Orbis-Cascade-Alliance/harvester/wiki/APIs)

#### Exports
* [DPLA RDF](https://github.com/Orbis-Cascade-Alliance/harvester/wiki/DPLA-RDF)
* [Primo OAI-PMH](https://github.com/Orbis-Cascade-Alliance/harvester/wiki/Primo-OAI-PMH)