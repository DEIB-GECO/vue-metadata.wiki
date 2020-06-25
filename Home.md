[**GenoSurf**](http://gmql.eu/genosurf/) is an integrated metadata-based semantic search server for genomic datasets.
Welcome to the Wiki Page of our project!

We work within the [GeCo](http://www.bioinformatics.deib.polimi.it/geco/?home) (Data Driven Genomic Computing) group to improve genomic data interoperability.
In this specific project, we gather metadata from multiple heterogeneous sources (e.g., ENCODE, TCGA, Roadmap Epigenomics) and integrate them in a unified view using the [Genomic Conceptual Model (GCM)](http://www.bioinformatics.deib.polimi.it/geco/publications/conceptual_modelling.pdf), i.e., a conceptual schema for metadata, that summarizes the most important metadata information shared between different genomic data sources.
GenoSurf interface allows to specify filters, i.e., specific values for attributes such as "technique" or "data type" and retrieve a list of available genomic items that match the search. Items are typically files of genomic regions containing coordinates and their properties. 

The search server interface is composed by modules, described in the following picture:

![screencapture_frames](images/screencapture_frames.png "screencapture_frames")

1. [Top menu bar](Top-menu-bar):
we provide buttons to navigate between the different provided services and documentation.
1. [Query utilities](Query-utilities):
we provide functionalities to handle queries.
1. [Data search](Data-search):
in this part we provide the search functionality over structured data. We display well-curated attributes (specifically the ones of the Genomic Conceptual Model), whose content can be set on three levels: 
the original one, the one containing synonyms and alternative syntax, and the one with ontological expansion.
1. [Key-value search](Key-value-search):
in this part we provide the possibility to search using key-value metadata, as it was retrieved from original sources.
1. [Results visualization](Results-visualization):
below the two search parts, we show the results of the input queries, available in three different visualizations tabs.

The most critical aspect of the interface is the interplay between the [Data search](Data-search), 
the [Key-value search](Key-value-search), and the [Results visualization](Results-visualization) parts.
The two parts can be used independently from each other or together to produce articulated interplays. The results are updated at each change in the two search parts.

Search results can be exploited using the procedures described in the [Use results](Use-results) page.

A number of interesting queries are described in the [Example queries](Example-queries) page and made available in the interface in the drop-down menu "Predefined queries".

All services used in the interface are implemented using our [GenoSurf RESTful API](http://geco.deib.polimi.it/genosurf/api).

If you are interested in our data integration pipeline, which builds the database that feeds GenoSurf, please refer to [Metadata-Manager](https://github.com/DEIB-GECO/Metadata-Manager/) project.

Please be aware that the data repository and interface are undergoing continuous improvements and new data ingestion. Therefore the documentation hereby provided may at times provide outdated information, counts or figures. We apologize in advance for such misalignments, which in any case should not compromise the clarity of this introductory guide.

### Video tutorials
If you wish to see the video tutorials of the interface, please visit these YouTube links:
* [Simple Data Search](https://www.youtube.com/watch?v=cjH0oXu3iyo&list=PLfWxoOMC6swIJ2Fzd9qQR-PVYfaP3C501&index=1)
* [Query Utilities](https://www.youtube.com/watch?v=utBTrarjDvM&list=PLfWxoOMC6swIJ2Fzd9qQR-PVYfaP3C501&index=3)
* [Using the Semantic Options](https://www.youtube.com/watch?v=1AySSLp4Ie4&list=PLfWxoOMC6swIJ2Fzd9qQR-PVYfaP3C501&index=5)
* [Key-value Search](https://www.youtube.com/watch?v=xOoiH_dTjBE&list=PLfWxoOMC6swIJ2Fzd9qQR-PVYfaP3C501&index=7)
* [Combine Data and Key-value Search Results](https://www.youtube.com/watch?v=sqfmzxNS1kQ&list=PLfWxoOMC6swIJ2Fzd9qQR-PVYfaP3C501&index=9)
* [Combine Query Conditions](https://www.youtube.com/watch?v=_Od2GV45p14&list=PLfWxoOMC6swIJ2Fzd9qQR-PVYfaP3C501&index=11)
* [Get Cancer Data Divided by Patient](https://www.youtube.com/watch?v=bzuGblTZKJU&list=PLfWxoOMC6swIJ2Fzd9qQR-PVYfaP3C501&index=13)
* [Use GenoSurf Results in GMQL](https://www.youtube.com/watch?v=JH_Lh5qRPJQ&list=PLfWxoOMC6swIJ2Fzd9qQR-PVYfaP3C501&index=15)


### Website's browser compatibility
| OS Version | Chrome | Firefox | Microsoft Edge | Safari | Opera |
| --- | --- | --- | --- | --- |  --- |
| Linux	CentOS 7 | 74.0.3729.169 | 67.0 | n/a | n/a | not tested |
| MacOS	Mojave | 74.0.3729.169 | 67.0 | n/a | 12.1.1 | 60.0.3255.160 |
| Windows 10 | 74.0.3729.169 | 67.0 | not compatible (up to 18) | n/a | not tested |

Note that IE11 and Safari 9 are supported only with polyfill, while IE9 / IE10 are not supported.



