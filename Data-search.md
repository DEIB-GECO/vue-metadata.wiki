The **Data search** section serves as a primary tool for querying the repository with GenoSurf.
It is based on the choice of a restricted number of attributes which are considered relevant for many genomic sources and are present in most of them (sometimes just for specific data types, e.g., 'Target' and 'Antibody' are only available in ChIP-seq data).
The available attributes and their organization are explained in the [Genomic Conceptual Model (GCM)](http://www.bioinformatics.deib.polimi.it/geco/publications/conceptual_modelling.pdf) paper, which introduces the conceptualization of our integration effort.

We allow to set three different levels of semantic enrichment:
![data_search](images/data_search.png "data_search")
* `Original`: searches using metadata unchanged from the original data sources;
* `Synonym`: searches using original metadata plus related ontological term synonyms;
* `Expanded`: searches using original metadata, ontological terms, and their hypernyms and hyponyms.

The field **Selected query** is dynamically compiled to show in a single point which values have 
been selected in the table below. 

The search can be defined in a table which contains general characteristics or properties of genomic region data files.
It is organized in four parts:
* **Management**: contains information on the organizations/projects which are behind the production of each experiment;
* **Extraction**: encapsulates information useful to retrieve items which are homogeneous for data analysis;
* **Biology**:  describes the biological process observed in the experiment, in particular the sample being sequenced (derived from a tissue or a cell culture) and its preparation, including its donor;
* **Technology**: includes the technological process and features analyzed in the experiment.

For each part, multiple attributes are included, making available several values that can be selected through drop-down menus.
At the side of each possible value we report the number of items available in the repository with such value.

The user can compose desired queries by combining values from all the drop-down menus. 
Note that the special value N/D indicates null values 
(i.e., it allows to select items that do not feature that particular attribute).
Queries retrieve a list of items, which are processed region data files.

![data_search_table](images/data_search_table.png "data_search_table")

The advanced data search semantic enrichment options (`Synonym` and `Expanded`) are applied only to some 
of the attributes in the shown table. These have been annotated using specialized ontologies.
Precisely, we currently support enrichment on: Content type, Platform, Tissue, Cell/Cell line, Disease, Ethnicity, Species, Technique, Feature, and Target.

The interface allows to choose multiple values in one attribute drop-down list at the same time
(these are considered as _alternative_). Values chosen over different attributes, instead, 
are considered as _conditions that should coexist_ in the resulting items.

In the following example, the user is choosing all items that have Data type of either 
"copy number segment" **or** "exon quantification", **and** that have Assembly "grch38" 
**and** Tissue "kidney".

<p align="center">
<img src="images/conjunctive_disjunctive_new.png" width="400">
</p>

In this example the composed query is displayed as **Selected query** as follows:

![selected_query_new](images/selected_query_new.png "selected_query_new")

The age field needs particular attention as it works in a different way with respect to the others.

![age_field](images/age_field.png "age_field")

The user can specify a minimum age value, a maximum age value, and a temporal unit. 
The N/D flag can be checked to include items where the age is not defined. 
When the parameters are set, <img src="images/APPLY_age_button.png" width="50"> must be pressed to make the selection effective. 
Under the Min.age (respectively Max.age) field we indicate (in grey small font) the minimum (respectively maximum) age value available in the currently selected dataset.
If non-valid numbers are inserted (e.g., Min.age lower or Max.age higher than the shown boundaries), 
the query will return  an empty result set. 
<img src="images/CLEAR_age_button.png" width="50"> resets the filter on age and deletes it from the current query.

#### Synonym search
Note that when we input the query `cell: [ 'imr-90']` using the `Synonym` option, 
we find the same results as if we input 
`cell: ['imr-90','imr90','imr90 fetal lung fibroblasts cell line']`
using the `Original` option. 
This simple case shows the benefit of using the `Synonym` option, which uses alternative spellings, 
wordings, and terms to express the same concept.

#### Expanded search
When we input the query `tissue: ['intestine']` using the `Original` option, we cannot retrieve any item (i.e., there are no items annotated with this specific string directly in the data sources). However, a number of values which contain this string are available (i.e., 'gi intestine', 'small intestine', 'fetal large intestine', 'fetal small intestine').
 
Instead, when we input the query `tissue: ['intestine']` using the `Expanded` option, we find 10,415 items.
These many items could have been alternatively retrieved by specifying the query:
`tissue: ['colon', 'rectum', 'sigmoid colon', 'small intestine', 'transverse colon', 'rectal mucosa', 'duodenum', 'colon crypt', 'peyer''s patch', 'fetal large intestine', 'duodenum mucosa', 'fetal small intestine', 'gi colon', 'gi intestine', 'gi duodenum', 'gi rectum', 'colonic mucosa']` using the `Original` option.
This simple case shows the benefit of using the `Expanded` option, which allows to select items annotated with hyponyms and parts of the specified concept.
