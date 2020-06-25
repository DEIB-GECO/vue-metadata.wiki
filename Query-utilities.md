At the top of the interface the **Query** section presents a number of utilities to handle the query which is searched in the platform.
![query_utilities](images/query_utilities.png "query_utilities")
It contains 4 buttons:
* CLEAR: it allows to reset the pre-existing selected attribute values and restart with a new query.
* MODIFY: it opens a dialog where the user can copy to clipboard the current query, modify it directly as a json document, or paste a new query. To make changes effective, press APPLY, to ignore them press CLOSE.
* DOWNLOAD: it downloads a query.txt file which contains the json document corresponding to the query performed on the system.
* UPLOAD: it allows to upload a .txt file which contains a prepared query in the form: `{"gcm":{},"type":"original","kv":{}}` (i.e., the same format as a downloaded query). When the file is selected in the local file system and "Open" is pressed, the system is automatically updated, by showing the items and statistics corresponding to the new selection. 

Moreover **Chose a predefined query**  is a drop-down menu with a number of interesting queries that demonstrate the usefulness of our interface. 

<p align="center">
<img src="images/predefined_queries.png" width="250">
</p>



When we choose, for example, the "Example 1 - disease content from multiple sources", in the **Selected query** field we observe
e.g., `disease: ['prostate adenocarcinoma'], assembly: ['grch38']`, which corresponds to automatic filling of the related 
drop-down fields. 
If the query is downloaded, it corresponds to:
`{"gcm":{"disease":["prostate adenocarcinoma"],"assembly":["grch38"]},"type":"original","kv":{}}`, where:
* _gcm_ contains the query selected in the [Data search](Data-search) section (upper part of the interface);
* _type_ corresponds to the radio button choice, possibly `Original`, `Synonym`, or `Expanded`;
* _kv_ contains the query selected in the [Key-value search](Key-value-search) section (below the Data search section).

The resulting found items are visualized in the [Results visualization](Results-visualization) table at the bottom of the page. 
In the case of Example 1, items from three different sources are retrieved (TCGA, 4778 items; ENCODE, 41 items; CISTROME, 2 items).



