This web service is available at admin/generateXML

An administrative web service is available for generating an RDF/XML data dump for a repository from three SPARQL queries that reassembles the triples back into a serialized RDF file. It requires one request parameter, `repository`, which must conform to the @mainagencycode.

It is used in the Admin panel to generate data dumps. The web service returns no HTML body, but an HTTP response code of 200 OKAY if it completes successfully. The service is an interface on an XPL model and is more efficient than constructing the workflow in the XForms engine directly.

## More Information
The generateXML web service is built upon [xpl/controllers/generate-rdfxml.xpl](https://github.com/Orbis-Cascade-Alliance/harvester/blob/master/xpl/controllers/generate-rdfxml.xpl). The SPARQL-to-RDF is done by [xpl/models/sparql/rdf.xpl](https://github.com/Orbis-Cascade-Alliance/harvester/blob/master/xpl/models/sparql/rdf.xpl). The three SPARQL queries are aggregated by the above XPL and piped through the XSLT stylesheet [ui/xslt/serializations/sparql/rdf.xsl](https://github.com/Orbis-Cascade-Alliance/harvester/blob/master/ui/xslt/serializations/sparql/rdf.xsl).