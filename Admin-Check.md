The Check web service is located at /admin/check.

The service iterates through one or more OAI-PMH sets (including paginations via resumptionToken) to return a total count of matching CHOs. This web service can be used for validation in the NWDA Tools before initiating the ingestion process.

There are three mandatory request parameters:

1. `sets` : URL-encoded OAI-PMH set URL(s), separated by '|'
1. `repository` : must match the @mainagencycode in the finding aid
1. `ark` : Must conform to the format, 'ark:/80444/xv43658', for example.

## More Information

This workflow is controlled by [xpl/controllers/check.xpl](https://github.com/Orbis-Cascade-Alliance/harvester/blob/master/xpl/controllers/check.xpl).