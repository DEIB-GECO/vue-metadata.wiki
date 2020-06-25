The **Variant search** section, just below the Data search section, allows searching sequencing based on the variants they have with respect to the reference nucleotide sequence, the impacts of such variants, and the amino acid changes with respect to reference protein sequences.
  
![key_value_search](images/key_value_search.png "key_value_search")
  
As a first choice, the user should select between:
* **Nucleotide Variant**-based search: XXX
* **Amino Acid Variant**-based search: YYY

In both scenarios, the user is provided with a series of drop-down menus to refine her search.

#### Amino Acid Variant-search results

XXX
 
#### Nucleotide Variant-search results

YYY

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

It memorizes the information of the search (explain an exampleXXXXXX)
A previously applied search can later be dismissed by pressing the <img src="images/delete_kv.png" width="60"> button.

#### Query composition

This part of the interface allows to choose multiple attributes and variants (of multiple kind) at a time. 
Note that, at each single search session (i.e., one **Selected query** panel), multiple selected variants are intended as _alternative_.
Instead, variants selected in different search sessions, are intended as _coexisting_ conditions in the resulting item set.

![selected_query_kv_multiple](images/selected_query_kv_multiple.png "selected_query_kv_multiple")

In the shown example, the user is choosing all items that have:

[Aminoacid_change: (gene_name = 'E', sequence_original = 'A', sequence_alternative = 'G') 
**OR**
Aminoacid_change: (gene_name = 'E', sequence_original = 'A', sequence_alternative = 'H')]
**AND**
[Nucleotide_change: (gene_name = 'E', sequence_original = 'C', sequence_alternative = 'T')]

