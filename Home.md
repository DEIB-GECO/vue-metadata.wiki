[**ViruSurf**](http://http://geco.deib.polimi.it/virusurf/) is an integrated search server for virus sequences and their variants.
Welcome to the Wiki Page of our project!

We work within the [GeCo](http://www.bioinformatics.deib.polimi.it/geco/?home) (Data Driven Genomic Computing) group to improve genomic data interoperability. While we have been mostly concerned with human genomics data in the past, we recently became very committed to viral genomics!

### NEED: The pandemic outbreak of the coronavirus disease COVID-19, caused by the virus species SARS-CoV2, has created unprecedented attention towards the genetic mechanisms of viruses. The sudden outbreak has also shown that the research community is generally unprepared to face pandemic crises in a number of aspects, including well-organized databases and search systems. We respond to such urgent need by means of a novel repository and search system collecting virus sequences and their properties, so as to facilitate current and future research studies.

###CONTENT: We are driven by the Viral Conceptual Model (VCM) [**ViruSurf**](https://www.biorxiv.org/content/10.1101/2020.04.29.067637v3) (submitted, [ER Conference 2020](https://er2020.big.tuwien.ac.at/)), which was developed by interviewing a variety of experts of the various aspects of virus research (including clinicians,  epidemiological experts, drug and vaccine developers). The conceptual model is general and applies to any virus. In the conceptual model, the sequence of the virus is the central information; sequences are analyzed from a biological perspective describing the virus species and the host environment, a technological perspective describing the sequencing technology, an organizational perspective describing the project which was responsible for producing the sequence and an analytical perspective describing properties of the sequence, such as known annotations (known genes, coding and untranslated regions...) and variants which are extracted by performing data analysis (both nucleotide variants with respect to the reference sequence for the specific species, amino acid variants corresponding to triplets of nucleotides).

###BACKGROUND: We have previously proposed another conceptual model focused on human genomics ([ER Conference 2017](https://doi.org/10.1007/978-3-319-69904-2_26)). We next developed and implemented a pipeline for genomic data integration ([IEEE-ACM TCBB 2020](https://ieeexplore.ieee.org/document/9104916)) and built a database for genomic sequences, searchable through the [GenoSurf Web Interface](http://gmql.eu/genosurf/) ([Database 2019](https://doi.org/10.1093/database/baz132)). Thanks to such previous knowledge in human genomics, we have been able to rapidly design VCM and then to deploy ViruSurf. 

###DATA: Currently, ViruSurf includes sequences of five important virus species (in addition to SARS-CoV1, also SARS-CoV2, Ebola, MERS and Dengue), that have been selected as they represent immediate threats to mankind; the pipeline is completed and virus species will be progressively added next. All these data are made available publicly by various resources, from which they can be downloaded and re-distributed. For what concerns SARS-CoV2 sequences, special arrangements have been agreed with GISAIDs, resulting in a GISAID-enabled version of ViruSurf. We also started a discussion with COG-UK in order to include their sequences.

###INTERFACE: The interface is composed of 4 sections: 
1. a menu bar to navigate the different services and their documentation;  
1. intuitive query utilities; 
1. the search interface over the core database attributes regarding Sequence, Virus, HostSample, SequencingProject and ExperimentType; 
1. the search interface over AminoacidVariant or NucleotideVariant information (and their impact);
1. a result visualization section, showing the resulting sequences.

The interface enables an interplay between search performed with 3. and 4. parts, thereby allowing to build complex queries given as the logical conjunction of a sequence of filters set in 3. and choice boxes defined in 4.; the conjunction is of arbitrary length. Results are updated at each step to reflect the additional search conditions, and the counts are dynamically displayed to help users in assessing if query results match their intents.

###EXAMPLE OF DATA BROWSING: Sequence  “NC_045512” points to the RefSeq complete sequence “Wuhan-Hu-1”, curated by “NCBI”; it is referenced in six different SequencingProjects, retrieved using “Illumina” SequencingTecnology and “Megahit v. V1.1.3” AssemblyMethod; it has 56 corresponding region Annotations including 11 genes (ORF1ab, S, ORF3a, E, M ORF6, ORF7a, ORF7b, ORF8, N, ORF10); it was collected in China from a “Homo Sapiens” HostSample in December 2019. Interestingly, this sequence end with a 3' UTR (untranslated region) that contains a basepair exception - Alignment to the Rfam model implies coordinates 29740:29758 form a noncanonical C:T basepair, but the homologous positions form a highly conserved C:G basepair in other viruses, including SARS (NC\_004718.3).
“MT325590” is an example of an alternative complete genome for the “Severe acute respiratory syndrome coronavirus 2” SpeciesName of the Virus; the sample was derived from “human nasopharyngeal swab” IsolationSource, extracted in “North Carolina” Region, “USA” Country on “March 7 2020” CollectionDate. 

###NOVELTY AND IMPACT: By means of complex queries over our conceptual model it is possible to support virus research; this is not currently supported by any existing system focused on virus research, which typically offer very nice visual interfaces but limited search capabilities. We cite two examples from https://www.biorxiv.org/content/10.1101/2020.04.29.067637v3:
Tang et al. (https://academic.oup.com/nsr/article/7/6/1012/5775463) claim that there are two clearly definable “major types” (S and L) of SARS-CoV2 in this outbreak, that can be differentiated by transmission rates. The S and L types can be clearly distinguished by just two tightly linked variants at positions 8,782 (within the ORF1ab gene from C to T) and 28,144 (within ORF8 gene from T to C). Arbitrary queries can correlate them to other variants or to the outbreak of COVID-19 in specific countries.
To support SARS-CoV2 vaccine design efforts, it is useful to track antigenic diversity. Typically, pathogen genetic diversity is categorized into distinct Clades (i.e., a monophyletic group on a phylogenetic tree). 
In Gudbjartsson et al. (https://www.nejm.org/doi/full/10.1056/NEJMoa2006100), specific sequence variants are used to define clades/haplogroups (e.g., the  “A group” is characterized by the 20,229 and 13,064 nucleotides, originally C mutated to T, by the 18,483 nucleotide T mutated to C, and by the 8,017, from A to G). VCM supports all the information required to replicate the definition of SARS-CoV2 clades proposed in the study.
 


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



