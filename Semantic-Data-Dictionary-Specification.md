/***
\begin{table*}[t]
  \caption{The Semantic Data Dictionary Specification}
  \label{tab:spec}
  \centerfloat
  \begin{tabular}{ccl}
    \toprule
    DM Column & Related Property & Description\\
    \midrule
    Attribute & \textit{rdf:type} & Class of attribute entry \\
    attributeOf & \textit{sio:isAttributeOf} & Entity having the attribute \\
    Column &  & Entry column header in dataset \\
    Comment & \textit{rdfs:comment} & Comment for the entry \\
    Definition & \textit{skos:definition} & Entry text definition\\
    Entity & \textit{rdf:type} & Class of entity entry \\
    Format & & Specifies the structure of the Unit value\\
    inRelationTo & \textit{sio:inRelationTo} & Entity that the role is linked to \\
    Label & \textit{rdfs:label} & Label for the entry \\
    Relation & & Custom relation that replaces inRelationTo \\
    Role & \textit{sio:hasRole} & Type of the role of the entry \\
    Time & \textit{sio:existsAt} & Time point of measurement \\
    Unit & \textit{sio:hasUnit} & Unit of Measure for entry \\
    wasDerivedFrom & \textit{prov:wasDerivedFrom} & Entity from which the entry was derived \\
    wasGeneratedBy & \textit{prov:wasGeneratedBy} & Activity from which the entry was produced \\
  \bottomrule
\end{tabular}
\end{table*}
***/