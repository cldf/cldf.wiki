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
                "propertyUrl": "http://cf.clld.org/v1/terms.rdf#id"
            },
            {
                "name": "Name",
                "propertyUrl": "http://cf.clld.org/v1/terms.rdf#name"
            },
            {
                "name": "Description",
                "dc:description": "Describe the method that was used to create the tree, etc.".
                "propertyUrl": "http://cf.clld.org/v1/terms.rdf#description"
            },
            {
                "name": "rooted",
                "datatype": "boolean",
                "dc:description": "Whether the tree is rooted (true) or unrooted (false) (or no info is available (null))"
            },
            {
                "name": "Tree_Type",
                "datatype": {"base": "string", "format": "summary|sample"},
                "propertyUrl": "http://cf.clld.org/v1/terms.rdf#treeType",
                "dc:description": "Whether the tree is a summary (or consensus) tree, i.e. can be analysed in isolation, or whether it is a sample, resulting from a method that creates multiple trees"
            },
            {
                "name": "Tree_File",                
                "dc:description": "References a file containing a Newick representation of the tree, labeled with identifiers as described in the LanguageTable (the [Media_Type](https://cldf.clld.org/v1.0/terms.html#mediaType) column of this table should provide enough information to chose the appropriate tool to read the newick)"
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
- New CLDF properties
  - `treeType`, 
  - `treeRooted`, 
  - [`treeBranchLengthUnit`](https://github.com/phlorest/phlorest/blob/d94528df53a895bc7918f7c5f7ac467fabc5053e/src/phlorest/metadata.py#L9-L16),
  - `mediaCompression` with values `zip` and `gzip` (other?) to be taken into account when reading Download_URL.
- A new module `Trees`? Might make sense, considering the amount of datasets already collected in Phlorest.
  - must have `LanguageTable` and `TreeTable`.
- Normative description how to retrieve the newick representation of a tree:
  - retrieve file content following https://github.com/cldf/cldf/blob/master/components/media/README.md#urls
  - determine file type (newick or Nexus)
  - pick matching tree in the file, based on 1-based index in case of newick files (in this case, `name` column in tree table must be an integer), based on tree name in case of nexus files.
- Normative description how the newick representation of a tree must be related to the items in LanguageTable: Each named node in the newick
  representation MUST be interpreted as foreign key into LanguageTable.


## Use cases

- `phlorest`
- `lingtreemaps`
- `multitree` legacy
- Glottolog's family trees


## Issues

### Identifying nexus and newick files

- newick: mimetype `text/x-nh`, see https://en.wikipedia.org/wiki/Newick_format
- nexus: mimetype "application/octet-stream"? or "text/x-nexus"? See also https://en.wikipedia.org/wiki/Nexus_file . Maybe we just have to sniff for a leading `#NEXUS`? Maybe appropriate "sniffing" functionality must be implemented in [pycldf](https://pycldf.readthedocs.io/en/latest/media.html)

### Rooting

Do we need to have a CLDF property for this? I.e. is this essential for re-use? And if so, are all possible values known (just "rooted", "unrooted" (or ["free"](https://en.wikipedia.org/wiki/Tree_(graph_theory)#Rooted_tree)), "NA")?