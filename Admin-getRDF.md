The getRDF web service is located at /harvester/admin/getRDF.

The service iterates through one or more OAI-PMH sets (including paginations via resumptionToken) to generate RDF/XML which conforms to the DPLA data model. It does not perform the next phase of the ingestion process.

It accepts four request parameters:

1. `sets` : **required** URL-encoded OAI-PMH set URL(s), separated by '|'
1. `repository` : **required** must match the @mainagencycode in the finding aid
1. `target` : **required** the target designates the target platform for eventual aggregation. Accepted values are 'primo' or 'dpla'. Any other value (or null) will designate CHOs for aggregation in both systems. The target is captured as a literal in doap:audience in the ore:Aggregation.
1. `ark` : **optional** Must conform to the format, 'ark:/80444/xv43658', for example. If the ARK is not provided, then all CHOs which contain any ARK reference will be aggregated.
1. `mode` : **optional** If the mode is set to 'test', then the first 10 matching CHOs will be transformed, and iteration through resumptionTokens will not be performed. This is useful for testing the OAI-to-RDF XSLT transformation process without waiting for pagination through large data sets.

## More Information

This workflow is controlled by [xpl/controllers/getRDF.xpl](https://github.com/Orbis-Cascade-Alliance/harvester/blob/master/xpl/controllers/getRDF.xpl). See also [Data Model](https://github.com/Orbis-Cascade-Alliance/harvester/wiki/Data-Model)