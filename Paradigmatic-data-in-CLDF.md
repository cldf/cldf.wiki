## Overview

Paradigms are a common "data structure" used to collect, organize and analyze linguistic data. Thus, it seems desirable to specify paradigmatic in CLDF well enough to allow for interoperability.
In the simplest case, a paradigm is

> [... simply a list of all the possible grammatical forms of a word](https://people.umass.edu/sharris/in/gram/GrammarBook/GramPersPronouns.html)

In the following we explore examples of data and re-use cases to figure out a suitable representation of such data in CLDF.


## Examples

- Morphology (unimorph)
- pronouns


## Analysis

- computing syncretisms


## Data model

Following the "list of grammatical forms of a word" idea, paradigms could be modeled as follows:

- "words" (or "stems?") - considered as "units" of language could go into a `UnitTable` component:

ID | Name | Language_ID
--- | --- | ---
1 | hablar | spa

- "forms" are rows in a `FormTable`, which is expanded with a `unitReference` column, linking to the "word". The `parameterReference` of these forms links to grammatical concepts instead of lexical concepts.

With this data model, the [UniMorph schema](https://unimorph.github.io/schema/) would be represented as follows:

- `ParameterTable`: UniMorph's 23 "dimensions"

ID | Name
--- | ---
... | ...
p | person
n | number
... | ...

- [`CodeTable`](https://github.com/cldf/cldf/tree/master/components/codes): UniMorph's "features"

ID | Name | Parameter_ID
--- | --- | ---
... | ... | ...
p-1 | 1 | p
p-2 | 2 | p
p-3 | 3 | p
n-sg | SG | n
n-pl | PL | n
... | ... | ...

- `UnitTable`: UniMorph's "lemma"s

ID | Name | Language_ID
--- | --- | ---
1 | hablar | spa

- `FormTable`: UniMorph's "forms"

ID | Value | Language_ID | Parameter_ID | Code_ID | Unid_ID
--- | --- | --- | --- | --- | ---
1 | hablé | spa | p | p-1 | 1
2 | hablé | spa | n | n-sg | 1

Feature "bundles" in UniMorph terminology could then easily be extracted, e.g. from the SQLite version of a dataset as
```sql
select
    u.cldf_name,
    f.cldf_name, 
    ...
    max(case when f.cldf_parameterReference = 'p' then c.name end),
    max(case when f.cldf_parameterReference = 'n' then c.name end),
    ...
from
    formtable as f,
    unittable as u,
    parametertable as p,
    codetable as c
where
    f.cldf_unitReference = u.cldf_id and
    f.cldf_parameterReference = p.cldf_id and
    f.cldf_codeReference = c.cldf_id
group by
    u.cldf_name,
    f.cldf_name
```

## Discussion

The obvious drawback of the proposed data model is the amount of redundancy introduced. Duplicating the core information about a form for each of the 23 dimensions of meaning in the UniMorph schema is less than ideal.
An "implicit many-to-many relation" via list-valued `parameterReference` does not work here, since we also have to reference corresponding codes (and turning each code of feature into a parameter or dimensions feels wrong). 

As an alternative, one could introduce an additional association table between forms and parameters with rows `Form_ID`, `Parameter_ID`, `Code_ID`. Of course, this would feel a bit weird - having an empty `Parameter_ID` in `FormTable` and instead looking up parameter values in the association table. But possibly this confusion could be alleviated somewhat if this association table was a "proper" CLDF component, e.g. `FormValue` or even more semantically narrow `ParadigmCell`. The advantage of the latter proposal being simpler implementation of processing applications (only "paradigm-processors" would have to know about this component). An additional argument for the `ParadigmCell` approach is that is allows a simple way to model non-morphological paradigms (?), e.g. kinship. In that model, "kinship terms" would be modeled as the "dimensions of kinship", or set of parameters referenced in `ParadigmCell`s - rather than by hard-to-integrate concept lists for Concepticon.

The introduction of a `Unit` component also calls into question the decision to relate forms to lexical meanings and not "words" (i.e. units). But arguably, this can be justified because it models the common practice of selecting a particular word form (or stem, or root) for lexical comparisons.


## Reference catalogs

In the data model above, only the "list of forms" aspect is somewhat explicit - by tying forms to units. The fact that units are to be interpreted as "words" must be conveyed "out-of-band", e.g. in a table description. There's also no explicit indication of the parameters as "grammatical concepts". The latter could be supplied by explicit Grammaticon references - e.g. "person" would reference [Grammaticon's "person" concept](https://grammaticon.clld.org/concepts/105), defined as

> Person is a dimension of grammatical meaning which has three values [...]
