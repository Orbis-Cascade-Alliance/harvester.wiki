This web service is available at admin/generateJSON

An administrative web service is available for generating an JSON-LD data dump from a source RDF/XML. It requires one request parameter, `repository`, which must conform to the @mainagencycode. This is used for loading oxf:/apps/harvester/download/{$repository}.rdf.

It is used in the Admin panel to generate data dumps. The web service returns no HTML body, but an HTTP response code of 200 OKAY if it completes successfully. The service is an interface on an XPL model and is more efficient than constructing the workflow in the XForms engine directly.

## More Information
The generateTTL web service is built upon [xpl/controllers/generate-json-ld.xpl](https://github.com/Orbis-Cascade-Alliance/harvester/blob/master/xpl/controllers/generate-json-ld.xpl).