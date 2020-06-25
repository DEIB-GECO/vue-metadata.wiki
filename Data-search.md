The **Data search** section serves as a primary tool for querying the repository with ViruSurf.
It is based on the choice of a restricted number of attributes which are considered relevant for many genomic sources and are present in most of them.
The available attributes and their organization are explained in the [Viral Conceptual Model (VCM)](https://www.biorxiv.org/content/10.1101/2020.04.29.067637v3) paper, which introduces the conceptualization of our integration effort.

The field **Selected query** is dynamically compiled to show in a single point which values have 
been selected in the table below. 

The search can be defined in a table which contains general characteristics or properties of genomic region data files.
It is organized in four parts:
* **Virus**: includes info on the virus species to which sequences belong.
* **Host Organism**: includes the information about the collection of the sequence from the host organism.
* **Technology**:  includes the technological process and features analyzed in the experiment.
* **Organization**: contains information on the organizations/projects which are behind the production of each experiment.

For each part, multiple attributes are included, making available several values that can be selected through drop-down menus.
At the side of each possible value we report the number of items available in the repository with such value.

The user can compose desired queries by combining values from all the drop-down menus. 
Note that the special value N/D indicates null values 
(i.e., it allows to select items that do not feature that particular attribute).
Queries retrieve a list of items, which are processed region data files.

![data_search_table](images/data_search_table.png "data_search_table")

The interface allows to choose multiple values in one attribute drop-down list at the same time
(these are considered as _alternative_). Values chosen over different attributes, instead, 
are considered as _conditions that should coexist_ in the resulting items.

In the following example, the user is choosing all sequences that are from either 
"Connecticut" **or** "New York", **and** that have "GC% > 35" 
**and** are partial (non-complete).

<p align="center">
<img src="images/conjunctive_disjunctive_new.png" width="400">
</p>

In this example the composed query is displayed as **Selected query** as follows:

![selected_query_new](images/selected_query_new.png "selected_query_new")


Note that some fields are numerical (age, length, GC% and N%) and thus we provide the possibility to specify a minimum and a maximum value as a range. In addition, the user can check/uncheck the N/D flag, meaning that the sequences that do not have/do have (respectively) that field should be included in the results.

Similarly, we provide collection date and submission date with appropriate input calendar-like dropdowns. Also in this case the user may specify a lower and an upper bound to a range and include/exclude N/D (null values).
