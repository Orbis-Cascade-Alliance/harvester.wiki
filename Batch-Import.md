The Batch Import page accepts a relatively simple XML file with OAI-PMH set listings and the associated repository code (from the @mainagencycode of the finding aid's `<eadid>`). The format is as follows:

    <sets>
	    <set>
		    <url>{oai-pmh set URL}</url>
		    <repository>{@mainagencycode}</repository>
	    </set>
	    <set>
		    <url>{oai-pmh set URL}</url>
		    <repository>{@mainagencycode}</repository>
	    </set>
    </sets>

The import process first validates the sets before moving to the ingestion phase, with user input. The batch import is likely to be used only rarely, as most finding aids coming into the NWDA system will be validated and ingested individually. The batch import is useful in the event that sweeping changes are made to the RDF data model or the OAI-PMH transformation process.

1. Upload the XML file.
1. On the next screen, click the Validate button. The validation process performs the following checks:
  * Verifies that the repository code in the XML set matches a valid repository in the Harvester triplestore.
  * Verifies that the URL returns a well-formed XML response in the OAI-PMH namespace. The check will be performed on subsequent pages, if a resumptionToken is provided.
  * Counts CHOs that contain an 'ark:/' in dc:relation.
1. If at least one set is valid and contains at least one CHO, an Ingest button will appear. This button will iterate through all valid sets to generate RDF/XML, delete current triples associated with the set URL from the triplestore, and then refresh the store with the RDF--essentially following the admin/ingest workflow, but in a batch.

This can be an intensive process, and may take several minutes if pagination of OAI sets is necessary.