The data model for the Harvester conforms to the latest version of the DPLA Metadata Profile. An example from Boise State University is as follows:

	<dpla:SourceResource rdf:about="http://digital.boisestate.edu/cdm/ref/collection/roach/id/79">
		<dcterms:title>Boise Fire Department Engine</dcterms:title>
		<dcterms:date rdf:datatype="http://www.w3.org/2001/XMLSchema#gYear">1910</dcterms:date>
		<dcterms:subject>Fire fighters; Fire engines; Horse-drawn vehicles; Horses;</dcterms:subject>
		<dcterms:type>image;</dcterms:type>
		<dcterms:format>image/jpeg</dcterms:format>
		<dcterms:language>eng;</dcterms:language>
		<dcterms:description>Six firefighters ride on a fire engine pulled by three horses. The firefighters are putting on their uniforms as the engine is in motion. Sign on engine reads "B.F.D." The
			phrase "Topping Photo 1910" is handwritten on the photograph.</dcterms:description>
		<dcterms:isPartOf rdf:resource="http://nwda.orbiscascade.org/ark:/80444/xv61544"/>
		<dcterms:relation rdf:resource="http://digital.boisestate.edu/oai/oai.php?verb=ListRecords&amp;metadataPrefix=oai_qdc&amp;set=roach"/>
	</dpla:SourceResource>
	<edm:WebResource rdf:about="http://digital.boisestate.edu/utils/getthumbnail/collection/roach/id/79">
		<edm:rights>placeholder</edm:rights>
	</edm:WebResource>
	<edm:WebResource rdf:about="http://digital.boisestate.edu/utils/getstream/collection/roach/id/79">
		<edm:rights>placeholder</edm:rights>
	</edm:WebResource>
	<ore:Aggregation>
		<edm:aggregatedCHO rdf:resource="http://digital.boisestate.edu/cdm/ref/collection/roach/id/79"/>
		<edm:isShownAt rdf:resource="http://digital.boisestate.edu/cdm/ref/collection/roach/id/79"/>
		<edm:dataProvider rdf:resource="http://nwda.orbiscascade.org/contact#idbb"/>
		<edm:provider rdf:resource="http://nwda.orbiscascade.org"/>
		<edm:preview rdf:resource="http://digital.boisestate.edu/utils/getthumbnail/collection/roach/id/79"/>
		<edm:object rdf:resource="http://digital.boisestate.edu/utils/getstream/collection/roach/id/79"/>
		<dcterms:modified rdf:datatype="http://www.w3.org/2001/XMLSchema#dateTime">2014-12-30T22:14:20.112-05:00</dcterms:modified>
	</ore:Aggregation>

The CHO metadata is stored in the dpla:sourceResource object. Each image URL is designated with the edm:WebSource class, and the ore:Aggregation (which will be given a URI upon ingestion into DPLA) points to the CHO URI with edm:aggregatedCHO and edm:isShownAt. The edm:dataProvider is the URI of the repository in the NWDA system. This URI must match that in the NWDA repository metadata RDF. The edm:preview contains a link to the thumbnail, and the edm:object is a large-scale image URL. The dcterms:modified is the date of ingestion. It is used by the Harvester's front end Atom feed.

There are two important things to note about the dpla:SourceResource: 

1. The dcterms:isPartOf links to the finding aid URI.
1. The object must contain a dcterms:relation which points to the source OAI-PMH set. This is necessary for purging triples through the ingest process when the ARK is not supplied.

## More Information
The transformation is controlled by [ui/xslt/serializations/oai/rdf.xsl](https://github.com/Orbis-Cascade-Alliance/harvester/blob/master/ui/xslt/serializations/oai/rdf.xsl). Most DC elements map to DC Terms, but note the XSLT views and resources templates for generating the edm:preview/edm:object and edm:WebResources. Conditionals are present for extracting image URLs based upon institution. WSU and Boise State both use contentDM, and so these conditionals can be extended for additional repository codes.

	<!-- edm:WebResource -->
	<xsl:template name="resources">
		<xsl:param name="cho_uri"/>
		<xsl:choose>
			<!-- contentDM institutions -->
			<xsl:when test="$repository='waps' or $repository='idbb'">
				<!-- get thumbnail -->
				<edm:WebResource rdf:about="{replace($cho_uri, 'cdm/ref', 'utils/getthumbnail')}">
					<edm:rights>placeholder</edm:rights>
				</edm:WebResource>
				<edm:WebResource rdf:about="{replace($cho_uri, 'cdm/ref', 'utils/getstream')}">
					<edm:rights>placeholder</edm:rights>
				</edm:WebResource>
			</xsl:when>
			<!-- University of Montana -->
			<xsl:when test="$repository='mtg'">
				<xsl:if test="dc:description[contains(., '.jpg')]">
					<edm:WebResource rdf:about="{dc:description[contains(., '.jpg')]}">
						<edm:rights>placeholder</edm:rights>
					</edm:WebResource>
				</xsl:if>
			</xsl:when>
		</xsl:choose>
	</xsl:template>
	<!-- views -->
	<xsl:template name="views">
		<xsl:param name="cho_uri"/>
		<xsl:choose>
			<!-- contentDM institutions -->
			<xsl:when test="$repository='waps' or $repository='idbb'">
				<!-- get thumbnail -->
				<edm:preview rdf:resource="{replace($cho_uri, 'cdm/ref', 'utils/getthumbnail')}"/>
				<edm:object rdf:resource="{replace($cho_uri, 'cdm/ref', 'utils/getstream')}"/>
			</xsl:when>
			<!-- University of Montana -->
			<xsl:when test="$repository='mtg'">
				<xsl:if test="dc:description[contains(., '.jpg')]">
					<edm:preview rdf:resource="{dc:description[contains(., '.jpg')]}"/>
				</xsl:if>
			</xsl:when>
		</xsl:choose>
	</xsl:template>