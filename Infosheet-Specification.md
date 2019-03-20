## Infosheet (draft)

The Infosheet is used to organize these tables, and contains information about the scientific study, such as the name, identifier, or link to the study description, in addition to the location of the other SDD tables. If the locations of the SDD tables are populated in the Infosheet, they override the locations set in the configuration file.
<!--
### Example Infosheet table structure
The structure of the infosheet has been updated to support Distribution Level Dataset Descriptions from the HCLS Standards (https://www.w3.org/TR/hcls-dataset/). An example of an infosheet is shown below.

| Attribute        | Value                         |
|------------ | -------------|
|Type|http://purl.org/dc/dcmitype/Dataset|
|Title|A Study on Cheese|
|Alternative Title|Cheese Study 1.1|
|Comment|"This is the first updated version of the initially submitted cheese dataset."|
|Description|"This dataset describes the properties of cheese. Most of them included are very tasty, though some are quite smelly."|
|Date Created|2018-09-18|
|Creators|Sabbir Rashid|
|Contributors|Sabbir's friends|
|Publisher|Sabbir's Publisher|
|Date of Issue|2018-09-18|
|Link|http://cs.rpi.edu/~rashis2/ont/cheese|
|Identifier|cheese-2018-1.1|
|Keywords|"cheese,swiss,provolone,american cheese,cheddar"|
|License|MIT Licence|
|Rights|Rights Reserved|
|Language|English|
|Version|1.1|
|Version Of|Cheese Study 1.0|
|Previous Version|1.0|
|Standards|https://www.iso.org/iso-22000-food-safety-management.html|
|Source|...|
|File Format|csv|
|Documentation|...|
| Dictionary Mapping | http://...                    |
| Codebook         | http://...                    |
| Code Mapping   | http://...                    |
| Timeline         | http://...                   |
| Imports          | http://hadatac.org/ont/chear/ |

### Example Generated Dataset Metadata

The generated dataset metadata RDF from this example is shown below:
A header for the nanopub is created.
<pre>
@prefix cheese-kb: &lt;http://idea.rpi.edu/kb/cheese#>.
cheese-kb:head-dataset_metadata { 
    cheese-kb:nanoPub-dataset_metadata    rdf:type    np:Nanopublication ;
        np:hasAssertion    cheese-kb:assertion-dataset_metadata ;
        np:hasProvenance    cheese-kb:provenance-dataset_metadata ;
        np:hasPublicationInfo    cheese-kb:pubInfo-dataset_metadata .
}
</pre>
An assertion graph is created.
<pre>
cheese-kb:assertion-dataset_metadata {
    cheese-kb:dataset    rdf:type    &lt;http://purl.org/dc/dcmitype/Dataset&gt; ;
        &lt;http://purl.org/dc/terms/title&gt;    "A Study on Cheese"^^xsd:string ;
        &lt;http://purl.org/dc/terms/alternative&gt;    "Cheese Study 1.1"^^xsd:string ;
        &lt;http://www.w3.org/2000/01/rdf-schema#comment&gt;    "This is the first updated version of the initially submitted cheese dataset."^^xsd:string ;
        &lt;http://purl.org/dc/terms/description&gt;    "This dataset describes the properties of cheese. Most of them included are very tasty, though some are quite smelly."^^xsd:string ;
        &lt;http://xmlns.com/foaf/0.1/page&gt;    &lt;http://cs.rpi.edu/~rashis2/&gt; ;
        &lt;http://semanticscience.org/resource/hasIdentifier>    
            [ rdf:type    &lt;http://semanticscience.org/resource/Identifier&gt; ; 
            &lt;http://semanticscience.org/resource/hasValue&gt;    "cheese-2018-1.1"^^xsd:string ] ;
        &lt;http://www.w3.org/ns/dcat#keyword&gt;    "cheese","swiss"^^xsd:string,"provolone"^^xsd:string,"american cheese"^^xsd:string,"cheddar"^^xsd:string ;
        &lt;http://purl.org/dc/terms/license&gt;    "MIT Licence"^^xsd:string ;
        &lt;http://purl.org/dc/terms/rights&gt;    "Rights Reserved"^^xsd:string ;
        &lt;http://purl.org/dc/terms/language&gt;    "English"^^xsd:string ;
        &lt;http://purl.org/dc/terms/conformsTo&gt;    &lt;https://www.iso.org/iso-22000-food-safety-management.html&gt; ;
        &lt;http://purl.org/dc/terms/format&gt;    "csv"^^xsd:string .
}
</pre>
A provenance graph is created.
<pre>
cheese-kb:provenance-dataset_metadata {
    cheese-kb:assertion-dataset_metadata    &lt;http://www.w3.org/ns/prov#generatedAtTime&gt;    "2018-09-18T18:46:28Z"^^xsd:dateTime .
    cheese-kb:dataset    &lt;http://www.w3.org/ns/prov#generatedAtTime&gt;    "2018-09-18T18:46:28Z"^^xsd:dateTime  ;
        &lt;http://purl.org/dc/terms/created&gt;    "2018-09-18"^^xsd:date ;
        &lt;http://purl.org/dc/terms/creator&gt;    "Sabbir Rashid"^^xsd:string ;
        &lt;http://purl.org/dc/terms/contributor&gt;    "Sabbir's friends"^^xsd:string ;
        &lt;http://purl.org/dc/terms/publisher&gt;    "Sabbir's Publisher"^^xsd:string ;
        &lt;http://purl.org/dc/terms/issued&gt;    "2018-09-18"^^xsd:date ;
        &lt;http://www.w3.org/2002/07/owl/versionInfo&gt;    "1.1"^^xsd:string ;
        &lt;http://purl.org/pav/version&gt;    "1.1"^^xsd:string ;
        &lt;http://purl.org/pav/previousVersion&gt;    "1.0"^^xsd:string ;
        &lt;http://purl.org/dc/terms/isVersionOf&gt;    "Cheese Study 1.0"^^xsd:string .
}
</pre>
A publication information graph is created.
<pre>
cheese-kb:pubInfo-dataset_metadata {
    cheese-kb:nanoPub-dataset_metadata    &lt;http://www.w3.org/ns/prov#generatedAtTime&gt;    "2018-09-18T18:46:28Z"^^xsd:dateTime .
}
</pre>
-->