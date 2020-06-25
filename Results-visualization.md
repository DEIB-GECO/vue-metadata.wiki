Every choice in the [Data search](Data-search) and the [Key-value search](Key-value-search) sections
impacts the visualization of the results at the bottom of the page.

In the [Data search](Data-search) section, to trigger changes in the submitted query, it is sufficient to change values in the drop-down menus.
In other words, the results table is updated whenever the user either adds or removes a value by clicking on a 
drop-down menu element or types/deletes text directly in the text field).

In the [Key-value search](Key-value-search) section, to trigger changes in the submitted query, the user needs to press 
<img src="images/APPLY_button.png" width="60"> which consequently registers the choice.

At the bottom of the page we provide results section. 
The blue bar presents three different tabs to the user:
* SOURCE COUNT: lists the number of items aggregated by origin data source;
* DATASET COUNT: lists the number of items aggregated by dataset in which they are stored in our system (the user can process these datasets by using our GMQL engine at: [GenoMetric Query Language interface](http://gmql.eu));
* RESULT ITEMS: shows a description of the found items, each one corresponding to a genomic region data file.

### RESULT ITEMS
As an example, using the query
`tissue: ['uterus'], assembly: ['grch38']` in `Expanded` mode,
 the obtained result is:

![result_table_new](images/result_table_new2.png "result_table_new")

The count of visible items (in the example, 8740) is shown in the bottom right corner of the page 
(also visible when the page is scrolled up). 
In the bottom part of the table the user can select how many rows should be visible in the page. 
The default is 10, other options are 100 and 1000. 
Following/previous pages can be visualized using the left/right arrows.

The Replicated/Aggregated options are available to distinguish between two types of visualization.
In both, each row refers to one item:
* in the **aggregated view**, in case the item is derived from multiple Replicates/Biosamples/Donors,
some attributes may have multiple values concatenated by the pipe "\|" symbol;
* in the **replicated view** there is one row for each different Replicate (and consequently Biosample/Donor) 
contributing to a single item.

In the specific example, rows are 8740 in the aggregated mode, while 8757 in the replicated mode, 
meaning that there are items derived from multiple technical or biological replicates.

The <img src="images/SORT_FIELD_button.png" width="60"> button allows to re-organize the table visualization by selecting/deselecting fields to be visualized or hidden and by drag-and-dropping the attributes in different table columns.

For each item, when available, we provide the following fields:

- Extra: clickable link to visualize the complete list of metadata attribute-value pairs available for the item, retrieved from the source or calculated by our system
![one_line_pairs](images/one_line_pairs_new.png "one_line_pairs")
Note that on the top right corner of the metadata attribute-value pairs view the user can access 
a search functionality, which operates both on attributes and values
- Source: the consortia or higher program under which the experimental item was produced
- Source ID: the identifier used in the origin data source to uniquely reference the item data 
- Source URI: clickable link to download the item data file from the origin source (or to access the origin Web page, when a link is not available)
![one_line_source](images/one_line_source_new.png "one_line_source")
- Local URI: clickable link to download the region data file corresponding to the item from our system, when available 
(otherwise we indicate it is not available with N/D)
![one_line_local](images/one_line_local_new.png "one_line_local")
- Assembly: reference genome alignment of the item's regions
- Data Type: description of the specific kind of genomic data contained in the items of a dataset (e.g., “peaks”, “copy
number segments”, “gene expression quantification”)
- Technique: the assay used to perform the experiment from which the item is derived (e.g., “Chip-seq”, “Dnase-seq”,
“RRBS”)
- Feature: the specific genomic aspect described by the experiment (e.g., “Copy Number Variation”, “Histone Modification”, “Transcription Factor”)
- Target: the target gene or protein of an epigenomic experiment
- Biosample Type: the kind of material sample used for the experiment
- Cell: single cells (natural state), immortalized cell lines, or cells differentiated from specific cell types
- Tissue: the multicellular component in its natural state, or provenance tissue of cell
- Disease: the illness investigated within the sample
- Healthy: true for healthy/normal/control samples, False for non-healthy/tumoral samples
- Biosample ID: the identifier of the analyzed biological sample
- Gender: the gender/sex of the individual
- Age: the age of the individual from which the biological sample was derived (or cell line established).
- Ethnicity: the ethnicity/race information of the individual
- Donor ID: the identifier of the donor of the biological material (either a patient or the individual from which a cell line was started)
- Dataset: the name of the dataset containing the region data file corresponding to the item in our system, useful to aggregate homogeneous items with common properties
- File Format: the item data file format (e.g., “bed”, “narrowPeak”, “broadPeak”)
- Is Annotation: Boolean value to denote an item containing annotation information (i.e., Is Annotation = true), or an item containing experimental data (i.e., Is Annotation = false) 
- Content type: characterization of the content represented in the region data file corresponding to the listed item
- Platform: platform used for production of raw data files from which the processed data item is derived
- Pipeline: analysis steps used for the production of the processed data item and the file from which it is derived
- Antibody: the antibody used in the experiment
- Source Site: the physical site where material was analysed
- Project Name: the project context in which items are created
- Source Page: link (or more links) to view the page related to the item on the original source

Not available by default, but selectable through the <img src="images/SORT_FIELD_button.png" width="60"> button,
we make available also:
- Biological Replicate Number: progressive number of biosample on which the experimental protocol was performed
- Technical Replicate Number: progressive number of distinct replicates from the same biosample (each treated identically)
- Biological Replicate Count: the number of biosamples on which the experimental protocol was performed
- Technical Replicate Count: the number of distinct replicates from the same biosample (each treated identically)
- Species: the specific organism from which the biological sample was derived (or cell line established)

Note that most of the described fields can be used to order the rows of the table.
This can be enforced by clicking on the desired column name where an arrow, indicating the ascending (up) or descending (down) order
appears by hovering. For example the ascending order by Source ID corresponds to <img src="images/field_order_pointer.png" width="100">.

To understand which items are belonging to different replicates (thus the 'Aggregated' and the 'Replicated' modes show different row counts):
- Press <img src="images/SORT_FIELD_button.png" width="60"> button and, 
at the end of the list, select both Technical Replicate Count and Biological 
Replicate Count, move them at the beginning of the list, press APPLY
- Use the 'Aggregated' mode
- Press twice on Biological Replicate Count column name to apply the descending order
- Press twice on Technical Replicate Count column name to apply the descending order
- Visualize 100 Rows per page

We show an excerpt of the first lines 
![results_replicate_counts](images/results_replicate_counts.png "results_replicate_counts")
We can observe that two items derive from three technical replicates and many (13 to be precise)
derive from two technical replicates. This explains the mismatch of 17 rows between the Aggregated and the Replicated mode visualization.



### SOURCE COUNT
This tab shows the number of items aggregated by source name.
Results can be ordered by Source name or Count number of available items.
For the example query, 150 items are available from Cistrome datasets, 26 from ENCODE datasets, and 8564 from the TCGA datasets.

<p align="center">
<img src="images/source_count_new.png" width="600">
</p>

### DATASET COUNT
This tab shows the number of items aggregated by dataset name.
Results can be ordered by Dataset name or Count number of available items.
The result for the example query is shown below:

<p align="center">
<img src="images/dataset_count_new.png" width="600">
</p>