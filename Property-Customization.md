#### Customization of properties used in generating KG

By specifying the associated properties with certain columns of the Dictionary Mapping Table, the properties used in generating the knowledge graph can be customized.

The default set of properties are shown below.

| Column | Property | 
|------------ | -------------| 
| Attribute    | _rdf:type_ | 
| attributeOf | _sio:isAttributeOf_ | 
| Comment | _rdfs:comment_ | 
| Definition | _skos:definition_ |
| Entity | _rdf:type_ |
| inRelationTo | _sio:inRelationTo_ | 
| Label | _rdfs:label_ | 
| Role | _sio:hasRole_ | 
| Time | _sio:existsAt_ | 
| Unit | _sio:hasUnit_ | 
| wasDerivedFrom | _prov:wasDerivedFrom_ | 
| wasGeneratedBy | _prov:wasGeneratedBy_ | 