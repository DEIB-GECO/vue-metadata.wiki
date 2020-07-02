The **Variant search** section, just below the [Metadata search](Metadata-search) section, allows searching sequences based on the variants 
they have with respect to the reference nucleotide sequence,
the impacts of such variants (as an annotation obtained from [SnpEff](http://snpeff.sourceforge.net/SnpEff_manual.html)),
and the amino acid changes with respect to reference protein sequences.
   
As a first choice, the user should select between:
* **Add condition on amino acids**
* **Add condition on nucleotides**

![variant-search](images/variant-search.png "variant-search")

In both scenarios, the user is provided with a series of drop-down menus to refine her search.

#### Amino Acid Variant-search

![aminoacid-query](images/aminoacid_query.png "aminoacid-query")
 
#### Nucleotide Variant-search

![nucleotide-query](images/nucleotide_query.png "nucleotide-query")

#### Query composition

When the user selects <img src="images/ADD_COND_AA_button.png" width="240"> or <img src="images/ADD_COND_NUC_button.png" width="240">
a dedicated mask is opened, with a series of dropdown menus for filters selection (click on the <img src="images/INFO_button.png" width="20"> to read the filter definition).

Each search session can be submitted by pressing <img src="images/APPLY_button.png" width="60">.
In case the choice needs to be reset, the user can press <img src="images/CANCEL_button.png" width="60">.

Note that, when a variant search is running with a specific string, until either the 
<img src="images/APPLY_button.png" width="60"> or the <img src="images/CANCEL_button.png" width="60"> 
button is clicked, all other search options are disabled (specifically the upper 
[Metadata search](Metadata-search) part). This is necessary to prevent inconsistencies in the shown results.

Once the choice is accepted, it is registered as a **Nucleotide/Aminoacid query** panel, which memorizes the information of the search. 
A previously applied search can later be dismissed by pressing the <img src="images/REMOVE_CONDITION_button.png" width="120"> button.

A user can also add multiple search sessions (of the same kind, either amino acid or nucleotide) before pressing <img src="images/APPLY_button.png" width="60">.
To add another search query it is necessary to press  <img src="images/ADD_NEW_COND_button.png" width="120">, which registers the 
previous search and provides a new empty mask to insert a new search. This is added in 'disjunction' (i.e., _alternative_) to the previous one.

![aminoacid_query_combination](images/aminoacid_query_combination.png "aminoacid_query_combination")

Note that, when <img src="images/APPLY_button.png" width="60"> is pressed, the multiple variants selected in one **Nucleotide/Aminoacid query** panel are intended as _alternative_.

Once the result is saved (as described in the '**Aminoacid query**' or '**Nucleotide query**'), the user can open a new
search session by pressing again <img src="images/ADD_COND_AA_button.png" width="240"> or  <img src="images/ADD_COND_NUC_button.png" width="240">.
At this point, variants selected in different search sessions, are instead intended as _coexisting_ conditions in the resulting item set.
Note that amino acid variant searches and nucleotide variant searches can only be combined in different search sessions (therefore combined in disjunction).

![aminoacid_nucleotide_combination](images/aminoacid_nucleotide_combination.png "aminoacid_nucleotide_combination")

In the shown example, the user is choosing all items that have:

`(`

`Amino acid query: (gene_name = 'E', sequence_original = 'A', sequence_alternative = 'G') `

`**OR**`

`Amino acid query: (gene_name = 'E', sequence_original = 'A', sequence_alternative = 'H')`

`)`

`**AND**`

`Nucleotide query: (gene_name = 'E', sequence_original = 'C', sequence_alternative = 'T')`

