Every choice in the [Metadata search](Metadata-search) and the [Variant search](Variant-search) sections
impacts the visualization of the results at the bottom of the page.

In the [Metadata search](Metadata-search) section, to trigger changes in the submitted query, it is sufficient to change values in the drop-down menus.
In other words, the results table is updated whenever the user either adds or removes a value by clicking on a 
drop-down menu element or types/deletes text directly in the text field).

In the [Variant search](Variant-search) section, to trigger changes in the submitted query, the user needs to press "ADD NEW CONDITION" or "APPLY" <img src="images/APPLY_button.png" width="60">, which consequently registers the choice.

At the bottom of the page we provide a results section, i.e., a table that describes the sequences resulting from the selections of the user.

### RESULT ITEMS
As an example, using the query
`is_complete: ['false'], gc_percentage: {min_val: 35, max_val: null, is_null: false}, region: [' connecticut', ' new york']`, the obtained result is:

![result_table_new](images/result_table_new2.png "result_table_new")

The count of visible items (in the example, XXX) is shown in the bottom right corner of the page 
(also visible when the page is scrolled up). 
In the bottom part of the table the user can select how many rows should be visible in the page. 
The default is 10, other options are 100 and 1000. 
Following/previous pages can be visualized using the left/right arrows.

The <img src="images/SORT_FIELD_button.png" width="60"> button allows to re-organize the table visualization by selecting/deselecting fields to be visualized or hidden and by drag-and-dropping the attributes in different table columns.

For each item, when available, we provide the following fields:

- Source Page: link (or more links) to view the page related to the sequence on the original source
- Accession ID
- Strain
- Reference
- Complete
- Strand
- Length
- GC%
- N%
- Lineage(Clade)
- Seq. Technology
- Assembly Method
- Coverage
- Seq. Lab
- Submission date
- BioProject
- Database
- Host Species
- Host Species Taxon ID
- Host Gender
- Host Age
- Collection date
- Isolation source
- Origin Lab
- Country
- Region
- GeoGroup
- Virus Name
- Virus TaxonID
- Family
- Sub Family
- Genus
- Species
- Equivalent names
- MoleculeType
- Single stranded
- Positive stranded
- Sequence

Some fields are not available by default, but are selectable through the <img src="images/SORT_FIELD_button.png" width="60"> button

Note that the fields can be used to order the rows of the table. This can be enforced by clicking on the desired column name where an arrow, indicating the ascending (up) or descending (down) order appears by hovering. For example the ascending order by Source ID corresponds to <img src="images/field_order_pointer.png" width="100">.

We show an excerpt of the first lines 
![results_replicate_counts](images/results_replicate_counts.png "results_replicate_counts")

The <img src="images/DOWNLOAD_TABLE_button.png" width="100"> button can be used to download in .csv format the entire results table corresponding to the performed query.
