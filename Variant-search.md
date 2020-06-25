What if the search possibilities enabled by the [Data Search](Data-search) section are not enough?

The **Key-value search** section, just below the Data search section, allows searching data without 
having previous knowledge of the attribute names and data content (i.e., of the [Genomic Conceptual Model (GCM)](http://www.bioinformatics.deib.polimi.it/geco/publications/conceptual_modelling.pdf), which stands behind the integration effort). This is an additional tool for the user who wants to explore the original data in its entirety.
Alternatively, the **Key-value search** section can be employed to further refine an already active [Data search](Data-search).
  
![key_value_search](images/key_value_search.png "key_value_search")
  
As a first choice, the user should select between:
* **Key**-based search: free text search over all attributes names (i.e., keys), including original metadata and GCM field names;
* **Value**-based search: free text search over all attribute values, including original metadata and GCM field values.

In the Search text field the user can input the string to be searched among all original metadata.

In both Key and Value scenarios, the search can be performed choosing among two modes:
* **Exact** match: allows to search strings (keys or values) that _start and end_ as the input string;
* **Non-exact** match (default): allows to search strings (keys or values) that _contain_ the input string.

In both cases the search is case insensitive.
Note that also spaces, punctuation and underscores are considered, both as first and last characters 
(for example '\_', a common character used as separator of words in keys, and '\_\_', used as separator of groups in keys).
In both modes, we allow the use of a special character: **%**.
When used, this character has the meaning of "a string of any length and any character". 
For example, if we search 
`tissue%type` with _non-exact match_ mode, we can retrieve these matching keys:

<p align="center">
<img src="images/modulo_search.png" width="400">
</p>

Note that the user may intend to search exactly the symbol '%', for example contained in URLs or percentage 
levels specifications (e.g., 90-99%). In such case, the symbol needs to be escaped with a backslash, i.e., \\%.

#### Key-search results
This specific search works by matching an input against all the original attribute names (i.e., keys) available in our system.
For example, when a _non-exact_ key-search is performed using the string 'disease', we retrieve all key-value metadata pairs in which the key contains such string.
In this example, the **Genomic Conceptual Model** section shows the following results:

![key_search_gcm](images/key_search_gcm.png "key_search_gcm")

Note that this is an informative table, listing the resulting keys that can be found in the Genomic Conceptual Model. 
These attributes should indeed be queried using the [Data search](Data-search) section (i.e., upper part of the interface).
As a further information we indicate the number of distinct values available for that attribute and list the first random ten.

The **Original key-value pairs** section shows the following results:

![key_search_original](images/key_search_original.png "key_search_original")

Here, we only show the first 5 results, while from the interface it is possible to visualize all 38 by choosing 
'All' in the 'Rows per page:' option at the bottom of the table.
For each key, we indicate the number of distinct values available for that key. The user can visualize and select values of interest by clicking on <img src="images/values_button.png" width="35">.
As an example, we show the result of clicking on the values related to the key `biospecimen__admin__disease_code`.

![key_search_original_values](images/key_search_original_values.png "key_search_original_values")

In the example, we have selected as possible values `chol` and `kich` (respectively, Cholangiocarcinoma 
and Kidney Chromophobe).

Note that, in order to select items that have a specific key regardless of the associated value, the user should open
the tab which contains the related values, select 'All' in the 'Rows per page' option to visualize all values in a single page, and then select all values at one time by using the checkbox at the top of the table, as indicated in the following image.

![key_search_original_values_all_click](images/key_search_original_values_all_click.png "key_search_original_values_all_click")

 
#### Value-search results
Value-search works in a very similar way as the key-search. 
In both Genomic Conceptual Model part and Original key-value pairs part 
we show all key-value pairs in which the value contains the input string (either in _exact_ or _non-exact_ match mode).

As an example, when a _non-exact_ value-search is performed using the string 'tumor', we retrieve all key-value metadata pairs in which 
the value contains such string.
In this example, the **Genomic Conceptual Model** section shows the following results:

![value_search_gcm](images/value_search_gcm.png "value_search_gcm")

This table lists the resulting key-value pairs retrieved in the curated metadata.

These attributes could also be queried using the upper part of the interface, i.e., the [Data search](Data-search) section.
As a further information we indicate the number of items which feature that pair in their metadata.

The **Original key-value pairs** section shows the following results:

![value_search_original](images/value_search_original.png "value_search_original")

We only show the first 5 results, while from the interface it is possible to visualize all 195 by choosing 
'All' in the 'Rows per page' option at the bottom of the table. 

The user can select the proposed pairs one by one or, alternatively, all the pairs currently shown in the Genomic Conceptual Model table and in the Original key-value pairs table, by using the checkbox at the top left of each of the two tables, which automatically sets a check symbol on all rows.

#### Saving the query

To make the choice finally effective, the user must press <img src="images/APPLY_button.png" width="60">.
In case the choice needs to be reset, the user can press <img src="images/CANCEL_button.png" width="60">.
Note that, when a key value search is running with a specific string, until either the 
<img src="images/APPLY_button.png" width="60"> or the <img src="images/CANCEL_button.png" width="60"> 
button is clicked, all other search options are disabled (specifically the upper Data search part and the 
Key-value search bar). This is necessary to prevent inconsistencies in the shown results.

Once the choice is accepted, it is registered as a **Selected query** panel.
As an example, we show the one corresponding to the first key-search described in this page.

![selected_query_kv](images/selected_query_kv.png "selected_query_kv")

It memorizes the information of the search (the searched key was `disease` 
and the exact mode was `false`)  and reports that nothing was selected in the Genomic Conceptual Model part (i.e., gcm)
while in the Original key-value pairs part the selection framed items with the key `biospecimen__admin__disease_code` 
and related values either `chol` or `kich`.
A previously applied search can later be dismissed by pressing the <img src="images/delete_kv.png" width="60"> button.

#### Query composition

This part of the interface allows to choose multiple keys and values at a time. 
Note that, at each single search session (i.e., one **Selected query** panel), multiple selected 
key-value pairs are intended as _alternative_.
Key-value pairs selected in different search sessions, instead, are intended as _coexisting_ conditions in the resulting item set.

![selected_query_kv_multiple](images/selected_query_kv_multiple.png "selected_query_kv_multiple")

In the shown example, the user is choosing all items that have:

(biospecimen__admin__disease_code = 'chol' **OR** 
biospecimen__admin__disease_code = 'kich' **OR**
clinical_patient__history_immunological_disease = 'hashimoto's thyroiditis')

**AND**

biospecimen_sample__sample_type = 'primary tumor'.

