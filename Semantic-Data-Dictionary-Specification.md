The SDD is made up of several tables, including the Dictionary and Code Mapping tables, the Timeline, and the Codebook. 

#### Infosheet

The Infosheet is used to organize these tables, and contains information about the scientific study, such as the name, identifier, or link to the study description, in addition to the location of the other SDD tables. An example Infosheet template is shown below.

| Attribute        | Value                         |
|------------ | -------------|
| Study_Name      | Example Study                 |
| Study_ID        | 1                       |
| Study_Link      | http://...                    |
| Dictionary_Mappings | http://...                    |
| Codebook         | http://...                    |
| Code_Mappings   | http://...                    |
| Timeline         | http://...                   |
| Imports          | http://hadatac.org/ont/chear/ |

#### Dictionary Mappings

The bulk of the annotation is done using the Dictionary Mapping Table, which is used to annotate the columns of a given dataset. The SDD DM Specification is shown below.

| DM Column | Related Property | Description |
|------------ | -------------| -------------|
| Attribute    | _rdf:type_ | Class of attribute entry |
| attributeOf | _sio:isAttributeOf_ | Entity having the attribute |
| Column |  | Entry column header in dataset |
| Comment | _rdfs:comment_ | Comment for the entry |
| Definition | _skos:definition_ | Entry text definition|
| Entity | _rdf:type_ | Class of entity entry |
| Format | | Specifies the structure of the Unit value|
| inRelationTo | _sio:inRelationTo_ | Entity that the role is linked to |
| Label | _rdfs:label_ | Label for the entry |
| Relation | | Custom relation that replaces inRelationTo |
| Role | _sio:hasRole_ | Type of the role of the entry |
| Time | _sio:existsAt_ | Time point of measurement |
| Unit | _sio:hasUnit_ | Unit of Measure for entry |
| wasDerivedFrom | _prov:wasDerivedFrom_ | Entity from which the entry was derived |
| wasGeneratedBy | _prov:wasGeneratedBy_ | Activity from which the entry was produced |

#### Codebook

The Codebook table contains possible values of coded variables and their associated labels.
For variables with discrete values, when appropriate, we augment each possible value with mappings to corresponding concepts, as shown in the table below.

| Column | Code | Label    | Class  |

|------------ |------------ | -------------| -------------|
| race | 0  | white                           | chear:White                        |
| race | 1  | black                           | chear:BlackOrAfricanAmerican       |
| race | 2  | other                           | chear:OtherRace                    |
| edu  | 0  | high school degree or less      | chear:HighSchoolOrLess             |
| edu  | 1  | technical college or some college | chear:SomeCollege |
| edu  | 2  | college graduate                | chear:CollegeGraduate              |
| edu  | 3  | above			       | chear:AdvancedDegree              |
| smoke | 0  | no smoking in pregnancy         | chear:NonSmoker                    |
| smoke | 1  | some smoking in pregnancy       | chear:Smoker                      |
| insur | 0  | private/hmo/self-pay            | chear:NoPublicInsurance            |
| insur | 1  | public | chear:PublicInsurance | 

#### Timeline 

Customized time intervals can be specified in the Timeline sheet, which can be used to annotate the corresponding class and unit related to a given entry, as well start and end times of an event, and a connection to concepts that the entry may be related to. An example timeline is shown below.

| Name | Label | Type | Start | End | Unit | inRelationTo |

|------------ | -------------|------------ |------------ |------------ | -------------| -------------|
| ??visit1 | Visit 1 | chear:Visit | 4.71| 19.1 | sio:Week | ??conception |
| ??visit2 | Visit 2 | chear:Visit | 14.9 | 32.1 | sio:Week| ??conception | 
| ??visit3 | Visit 3 | chear:Visit | 22.9| 38.3 | sio:Week | ??conception |