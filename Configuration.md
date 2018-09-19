An example configuration file is shown below

<pre>
<b>[Prefixes]</b>
# Specify a file with the prefixes for existing ontologies used in your translation
<b>prefixes = Cheese/config/prefixes.txt</b>
# Specify the base uri to be associated with all triples minted by the script
<b>base_uri = cheese-kb</b>

<b>[Source Files]</b>
# Specify the location of the Dictionary Mapping file
<b>dictionary = Cheese/cheeseDM.csv</b>
# Specify the location of the Codebook file
<b>codebook = Cheese/cheeseCB.csv</b>
# Specify the location of the Code Mapping file
<b>code_mappings = code_mappings.csv</b>
# Specify the location of the Data file
<b>data_file = Cheese/cheese.csv</b>
# Specify the location of the Properties customization file
<b>properties = Cheese/cheeseProperties.csv</b>
# Specify the location of the Infosheet file
<b>infosheet = Cheese/cheeseInfosheet.csv</b>

<b>[Output Files]</b>
# Specify the location where the output RDF will be written to
<b>out_file = Cheese/output/cheese-kg.trig</b>
# Specify the location where the output SPARQL query will be written to
<b>query_file = Cheese/output/cheeseQ</b>
# Specify the location where the output SWRL model will be written to
<b>swrl_file = Cheese/output/cheeseSQRL</b>
</pre>