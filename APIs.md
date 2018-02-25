The Harvester public user interface presently includes two APIs.

## Get
The Get API is available via /harvester/apis/get

This API is an interface on top of a SPARQL query that gets all CHOs associated with a finding aid, including basic metadata like dcterms:title, edm:preview, and edm:object. The model performs two SPARQL queries sequentially--one to get a count of CHOs associated with the finding aid and one to get the CHO metadata, with a LIMIT of 100. The `page` parameter may be supplied when requesting an HTML response to change the SPARQL query OFFSET (($page - 1) * 100).

There are two accepted request parameters:
* `ark` : **required** Must conform to the format 'ark:/80444/xv43658'.
* `format` : **optional** If the format is 'xml', then the SPARQL XML response model is return. If the format is 'json', then the SPARQL JSON response model is returned. All other values for format return the default HTML response.
* `page` : **optional** The page parameter only affects the HTML response, which is is restricted to 100 CHOs per query. The page can be supplied automatically through the pagination buttons.

The GET API accepts HTTP Content Negotiation with the Accept header. The acceptable content types are `application/sparql-results+json`, `application/sparql-results+xml`, and `text/html`. Other types will result in an HTTP 406 Not Acceptable error. The Get API is handled by [xpl/controllers/conneg-get.xpl](https://github.com/Orbis-Cascade-Alliance/harvester/blob/master/xpl/controllers/conneg-get.xpl).

## Ask
The Ask API is available via /harvester/apis/ask

It requires one request parameter, `ark`, which must conform to the format 'ark:/80444/xv43658'. It yields an XML response of 'true' or 'false', e.g.:

    <response>true</response>

acording to whether there are CHOs associated with the finding aid. This API is used in the NWDA Researcher XSLT for creating a link to the Get API response in the finding aid's Collection Overview section.

## Redirect
The redirect API is available at /harvester/apis/redirect

It requires one request parameter, 'uri', which must match a URI for a Cultural Heritage Object ingested into the system. If the URI is valid, the API will submit a simple SPARQL query to get the ore:Aggregation URI that is internal the the harvester system (http://harvester.orbiscascade.org/record/*, where * is a hash encoded from the original CHO URI). The system generates a semantic 303 See Other redirect to the ore:Aggregation URI. An error yields an HTTP 400 response.

The function of this API is to easily view a CHO ingested into the harvester by providing its canonical URI, avoiding an intermediary step of manually entering a SPARQL query.