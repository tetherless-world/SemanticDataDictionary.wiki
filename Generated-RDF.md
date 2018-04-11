### Assertions
<pre>
chear-kb:t1weight-1	rdf:type	chear-kb:t1weight ;
    sio:isAttributeOf	chear-kb:mother-1 ;
    sio:hasUnit	obo:UO_0000009 ;
    sio:existsAt	chear-kb:visit1-1 ;
    sio:hasValue	"63.5029318"^^xsd:float .

chear-kb:race-1	rdf:type	chear-kb:race_cat_new ;
    sio:isAttributeOf	chear-kb:mother-1 ;
    rdf:type	chear:White ;
    rdfs:label	"White"^^xsd:string ;
    sio:hasValue	"0"^^xsd:integer .

nhanes-kb:ageyr-3	rdf:type	nhanes-kb:ageyr ;
    sio:isAttributeOf	nhanes-kb:subject-3 ;
    sio:hasUnit	sio:Year ;
    rdfs:comment	"Age in years"^^xsd:string ;
    sio:hasValue	"59"^^xsd:integer .

nhanes-kb:en-ucr-3	rdf:type	nhanes-kb:en-ucr , chebi:16737 .

nhanes-kb:ucr-3	rdf:type	nhanes-kb:ucr ;
    sio:isAttributeOf	nhanes-kb:en-ucr-3 ;
    sio:hasUnit	chear:MilligramPerDeciliter ;
    rdfs:comment	"Creatinine"^^xsd:string ;
    sio:hasValue	"192.0"^^xsd:float .
</pre>

### Role
<pre>
chear-kb:child-1	rdf:type	chear-kb:child;
    rdf:type	sio:Human;
    sio:hasIdentifier	chear-kb:id-1 ;
    sio:hasRole [	rdf:type	chear:Child ;
        sio:inRelationTo	chear-kb:mother-1 ] .

nhanes-kb:subject-3	rdf:type	nhanes-kb:subject;
    rdf:type	sio:Human;
    sio:hasIdentifier	nhanes-kb:seqn-3 ;
    sio:hasRole [	rdf:type	sio:SubjectRole ;
        sio:inRelationTo	nhanes-kb:study ] .

chear-kb:mother-1	rdf:type	chear-kb:mother;
    rdf:type	sio:Human ;
    sio:hasRole	[	rdf:type	chear:Mother ;
        sio:inRelationTo	chear-kb:child-1 ] .
</pre>

### Time
<pre>
chear-kb:conception-1	rdf:type	chear-kb:conception;
    rdf:type	chear:Conception ;
    sio:inRelationTo	chear-kb:child-1 .

chear-kb:visit1-1	rdf:type	chear-kb:visit1 ;
    rdf:type	chear:Visit ;
    rdfs:label	"Visit 1"^^xsd:string ;
    sio:hasStartTime	[ sio:hasValue 4.71 ] ;
    sio:hasEndTime	[ sio:hasValue 19.1 ] ;
    sio:hasUnit	sio:Week ;
    sio:inRelationTo	chear-kb:conception-1 .
</pre>

### Provenance
<pre>
chear-kb:t1bmi-1 prov:generatedAtTime	"2018-02-13T19:25:55Z"^^xsd:dateTime  ;
    prov:wasDerivedFrom	chear-kb:t1weight-1 ;
    prov:wasDerivedFrom	chear-kb:height-1 .

chear-kb:Concentration-2 prov:generatedAtTime "2018-02-13T19:54:18Z"^^xsd:dateTime  ;
    prov:wasDerivedFrom	chear-kb:Sample_matrix-2 ;
    prov:wasGeneratedBy	chear-kb:run-2 ;
    sio:inRelationTo	chear-kb:Analyte_Code-2 .

nhanes-kb:en-ucr-3	prov:generatedAtTime	"2018-02-14T04:24:07Z"^^xsd:dateTime  ;
    prov:wasDerivedFrom	nhanes-kb:urine-sample-3 .
    
nhanes-kb:urine-sample-3	prov:generatedAtTime	"2018-02-14T04:24:07Z"^^xsd:dateTime  ;
    prov:wasDerivedFrom	nhanes-kb:subject-urine-3 .
</pre>
