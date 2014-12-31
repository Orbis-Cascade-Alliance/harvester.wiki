The Harvester Administrative home page may be accessed by going to http://servername:8080/orbeon/harvester/admin/ (note the trailing slash). This is one of two XForms web pages in the backend, and it must be accessed directly via 8080 and not through the Apache web server proxy address.

Upon logging into the Admin page for the first time, the page may indicate that no repositories are present in the RDF triplestore. The presence of repository metadata is fundamental to the functionality of the Harvester. In the right sidebar there are three options:

1. Refresh Repository Metadata
1. Batch Import
1. Generate RDF Dumps

## Refresh Repository Metadata
Select the first option to refresh the repository metadata from the RDF/XML supplied by the NWDA site. The Harvester config.xml file contains the URL of this RDF file. Upon refreshing the triples, the user will see a table containing an alphabetical listing of repositories in the Orbis Cascade consortium, with the count of CHOs in the system for each institution, and a column for actions (presently, the only option available is to create RDF/XML, TTL, and JSON-LD data dumps on the server for public download). The actions will be enhanced once the NWDA Researcher site is more capable of providing data by means of REST and XQuery.

## Batch Import
The Batch Import functionality is covered on another page.

## Generate RDF Dumps
This action will iterate through all repositories with at least once CHO and generate static RDF/XML, TTL, and JSON-LD that are publicly available for download, linked on the Harvester public index page.