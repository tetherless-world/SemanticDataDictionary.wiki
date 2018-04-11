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
<pre>
