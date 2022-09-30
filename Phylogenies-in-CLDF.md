## Specification

- A new component `TreeTable`, roughly based on what's proposed here
  https://github.com/cldf/cldf/issues/96#issuecomment-942303341
  but with an additional `mediaReference` property to link to trees in newick/nexus files.
  ```json
  {
    "url": "trees.csv",
    "dc:conformsTo": "http://cldf.clld.org/v1.0/terms.rdf#TreeTable",
    "tableSchema": {
        "columns": [
            {
                "name": "ID",
                "propertyUrl": "http://cf.clld.org/v1/terms.rdf#id",
            },
            {
                "name": "Name",
                "propertyUrl": "http://cf.clld.org/v1/terms.rdf#name",
            },
            {
                "name": "rooted",
                "datatype": "boolean",
                "dc:description": "Whether the tree is rooted (true) or unrooted (false) (or no info is available (null))"
            },
            {
                "name": "type",
                "datatype": {"base": "string", "format": "summary|sample"},
                "dc:description": "Whether the tree is a summary (or consensus) tree, i.e. can be analysed in isolation, or whether it is a sample, resulting from a method that creates multiple trees"
            },
            {
                "name": "method",
                "dc:description": "Specifies the method that was used to create the tree"
            },
            {
                "name": "newick",
                "dc:format": "text/plain+newick",
                "dc:description": "Newick representation of the tree, labeled with identifiers as described in the LanguageTable"
            },
            {
                "name": "Tree_File",
                "propertyUrl": "http://cf.clld.org/v1/terms.rdf#mediaReference",
            },
            {
                "name": "Source",
                "separator": ";",
                "propertyUrl": "http://cf.clld.org/v1/terms.rdf#source",
            }
        ]
      }
    }
  ```
- A couple of CLDF properties as used in this component
- A new module `Phylogeny`? Might make sense, considering the amount of datasets already collected in Phlorest.


## Use cases

- `phlorest`
- `lingtreemaps`
