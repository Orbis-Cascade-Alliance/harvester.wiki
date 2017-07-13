The data underlying the [Agency namespace](https://github.com/Orbis-Cascade-Alliance/harvester/wiki/Agencies) are based on the Archives West repository records, but simplified down to only foaf:name and foaf:homepage. The repository metadata can be edited through the Admin panel, and are versioned in the [repository_records](https://github.com/Orbis-Cascade-Alliance/repository_records) Github repo.

	<?xml version="1.0" encoding="UTF-8"?>
	<rdf:RDF xmlns:xsd="http://www.w3.org/2001/XMLSchema#" 
		xmlns:foaf="http://xmlns.com/foaf/0.1/" 
		xmlns:rdf="http://www.w3.org/1999/02/22-rdf-syntax-ns#" 
		xmlns:arch="http://purl.org/archival/vocab/arch#" 
		xmlns:dcterms="http://purl.org/dc/terms/">
	    <arch:Archive rdf:about="http://harvester.orbiscascade.org/agency/orgrc">
		<foaf:name>Mt Hood Community College</foaf:name>
		<foaf:homepage rdf:resource="https://www.mhcc.edu"/>
	    </arch:Archive>
	</rdf:RDF>