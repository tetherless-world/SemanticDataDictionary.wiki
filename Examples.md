An example Dictionary Mapping from the CHEAR project is provided below.

| Column | Attribute | attributeOf | Unit | Time | inRelationTo | wasDerivedFrom | 
| ----------- | ----------- | ----------- | ----------- | ----------- | ----------- | ----------- | 
| id | sio:Identifier | ??child |  |  | ??study | |
| race | sio:Race | ??mother |  |  | | |
| age | sio:Age | ??mother | sio:Year |  ??visit1 | | |
| edu | chear:EducationLevel | ??mother |  | ??visit2 | | |
| insur | chear:InsuranceType | ??mother |  |  ??visit3 | | |
| urineam_3 | sio:Quality | ??sample3 |  |  ??visit3 | | |
| t1bmi | chear:BMI | ??mother | kg/m2 | ??visit1 | | t1weight, ??height|
| t1weight | chear:Weight | ??mother | kg | ??visit1 | | |
| smoke | chear:SmokingStatus | ??mother |  | ??pregnancy | | |
| birthwt | chear:Weight | ??child | g | ??birth | | |
| ??height | sio:Height | ??mother | | | | 

| Column | Entity | Role | inRelationTo | wasDerivedFrom | 
| ----------- | ----------- | ----------- | ----------- | ----------- |
| ??mother | sio:Human | chear:Mother |   ??child ||
| ??child | sio:Human | chear:Child |   ??mother ||
| ??birth | sio:Birthing |  |  ??child | |
| ??pregnancy | chear:PregnancyPeriod |    | ??birth | |
| ??conception | chear:Conception |  |  ??child | |
| ??sample3 | U | | | ??mother|