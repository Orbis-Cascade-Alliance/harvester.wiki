The Ingest web service is located at /harvester/admin/ingest.

The service iterates through one or more OAI-PMH sets (including paginations via resumptionToken) to generate RDF/XML which conforms to the DPLA data model. If the ARK is provided, all triples associated with the ARK (with the dcterms:isPartOf predicate) will be purged. If the ARK is not provided, all triples associated with the OAI-PMH set will be purged (with the dcterms:relation predicate). After the SPARQL/Update is successfully posted, the RDF/XML will be posted to the triplestore to complete the ingestion process.

It accepts three request parameters:

1. `sets` : **required** URL-encoded OAI-PMH set URL(s), separated by '|'
1. `repository` : **required** must match the @mainagencycode in the finding aid
1. `target` : **required** the target designates the target platform for eventual aggregation. Accepted values are 'primo' or 'dpla'. Any other value (or null) will designate CHOs for aggregation in both systems. The target is captured as a literal in doap:audience in the ore:Aggregation.
1. `ark` : **optional** Must conform to the format, 'ark:/80444/xv43658', for example. If the ARK is not provided, then all CHOs which contain any ARK reference will be aggregated.

## More Information

This workflow is controlled by [xpl/controllers/ingest.xpl](https://github.com/Orbis-Cascade-Alliance/harvester/blob/master/xpl/controllers/ingest.xpl). See also [Data Model](https://github.com/Orbis-Cascade-Alliance/harvester/wiki/Data-Model)