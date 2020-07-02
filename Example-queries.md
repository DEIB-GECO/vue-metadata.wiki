Please be aware that the data repository and interface are undergoing continuous improvements and new data ingestion. Therefore the examples hereby provided may at times provide outdated information, counts or figures. 
We apologize in advance for such misalignments, which in any case should not compromise the clarity of the explanation.

### Example 1 - Complete sequences from GenBank
Select sequences from GenBank database that are complete. These are currently 5489.

![example_complete](images/example_complete2.png "example_complete")

### Example 2 - Sequences from Illumina with 100X coverage
Select sequences that have been produced using the high quality Illumina technology with 100X coverage. These are currently 92.

![example_coverage](images/example_coverage.png "example_coverage")

### Example 3 - COG-UK sequences collected in May 2020
ViruSurf also contains [COG-UK](https://www.cogconsortium.uk/data/) data. The last update made publicly available is 
of May 8th. The interface can be used to filter only sequences that were collected during May 2020, which are 20.

![example_cog](images/example_cog.png "example_cog")

### Example 4 - Tang et al. 

#### S type (opposed to L type) of SARS-CoV2
[(Tang et al., 2020)](https://academic.oup.com/nsr/article/7/6/1012/5775463) claim that there are two clearly 
definable _major types_ (S and L) of SARS-CoV2 in this outbreak, 
that can be differentiated by transmission rates.
The S and L types can be clearly distinguished by just two tightly linked variants 
at positions 8782 (within the ORF1ab gene from T to C) and 28144 (within ORF8 gene from C to T, resulting into a change from Serine to Leucine at the 84 position of the ORF8 protein). 
[(MacLean et al., 2020)](https://academic.oup.com/ve/article/6/1/veaa034/5827470) later discredited the claims made in [(Tang et al., 2020)](https://academic.oup.com/nsr/article/7/6/1012/5775463)
stating the difficulty in demonstrating the existence or nature of a functional effect of a viral mutation.
ViruSurf can be used to perform a query to isolate the "S" type, based on the amino acid change in position 86 of gene ORF8.

`gene_name: ["orf8"], sequence_aa_original: ["l"], sequence_aa_alternative: ["s"], aa_position: {"min_val":84,"max_val":84}`

![example_tang_a](images/example_tang_a.png "example_tang_a")

#### Heteroplasmy of SARS-CoV-2 viruses in SARS-CoV2 patients

[(Tang et al., 2020)](https://academic.oup.com/nsr/article/7/6/1012/5775463) also suggests that patients that have the genotype Y (C or T) at both positions 8782 and 28144 (differing from the general trend of having respectively C and T) 
could have been infected with viruses from multiple strains of different types.

`"sequence_original": ["c"], "sequence_alternative": ["y"], "var_position": {"min_val": 8782, "max_val": 8782}
AND
"sequence_original": ["t"], "sequence_alternative": ["y"], "var_position": {"min_val": 8782, "max_val": 28144}`

![example_tang_b](images/example_tang_b.png "example_tang_b")

### Example 5 - Gudbjartsson et al. Icelandic A3 clade of SARS-CoV2

To support SARS-CoV2 vaccine design efforts, it is useful to track antigenic diversity. 
Typically, pathogen genetic diversity is categorized into distinct _clades_ 
(i.e., a monophyletic group on a phylogenetic tree). 
In [(Gudbjartsson et al., 2020)](https://www.nejm.org/doi/full/10.1056/NEJMoa2006100), 
specific sequence variants are used to define clades/haplogroups 
(e.g., the “A3 group” is characterized by the 11083 and 29742 nucleotides, originally G mutated to T, by the 1397 nucleotide G mutated to A, and by the 28688, from T to C). Specific definition of all groups is given in Table S3 in the paper [Appendix](https://www.nejm.org/doi/suppl/10.1056/NEJMoa2006100/suppl_file/nejmoa2006100_appendix.pdf). 

The proposed study was performed on residents of Iceland. 
However, ViruSurf supports all the information required to replicate the definition of SARS-CoV2 clades proposed in the study
on public sequences from GenBank.

![example_gubjar](images/example_gubjar.png "example_gubjar")

### Example 6 - Zhang et al. D614G mutation in the SARS-CoV-2 spike protein before/after March
Researchers at Scripps Research, Florida, found that the mutation, known as D614G 
(meaning that Aspartic acid mutated to Glycine in position 614 of spyke protein),
stabilized the virus’s spike proteins, 
which protrude from the viral surface and give the coronavirus its name. 
The number of functional and intact spikes 
on each viral particle was about five times higher because of this mutation, they found.
These spike proteins must attach to a cell for a virus to infect it. As a result, the viruses with D614G were far 
more likely to infect a cell than viruses without that mutation.
The [new study](https://www.scripps.edu/news-and-events/press-room/2020/20200612-choe-farzan-coronavirus-spike-mutation.html)
has already been spread by mass communication means, but the scientific manuscript [(Zhang et al., 2020)](https://www.scripps.edu/news-and-events/press-room/2020/20200611-choe-farzan-sars-cov-2-spike-protein.html)
has not been peer reviewed yet.

This mutation was previously detected to increase with an alarming speed. 
At the time of writing their manuscript, they observed that the G614 genotype was not detected in February
 and observed at low frequency in March (26%), but increased
rapidly by April (65%) and May (70%), indicating a transmission advantage
over viruses with D614.
We use Virusurf to show a similar trend.

When we select this mutation in GenBank sequences collected within the end of March 2020, we obtain 2669 (see figure):

![example_D614G_before_n](images/example_D614G_before_n.png "example_D614G_before_n")

out of the total sequences of the same period that are 4801, selected as below:

`collection_date: {"min_val":null,"max_val":"2020-03-31","is_null":false}`

In total sequences with the mutations are 54,5% of the total.

Instead, when we select this mutation in GenBank sequences collected from the start of April 2020, 
we obtain 1440 (see figure):

![example_D614G_after_n](images/example_D614G_after_n.png "example_D614G_after_n")

out of the total sequences of the same period that are 3204, selected as below:

`collection_date: {"min_val":"2020-04-01","max_val":null,"is_null":false}, database_source: ["genbank"]`

In total sequences with the mutations are 76% of the total.

### Example 7 - Chaw et al. G251V in ORF3
In addition to L84S, a G-T transversion at 26144 which caused an amino acid change in orf3 protein (G251V) is
also being investigated (see [(Chaw et al., 2020)](https://jbiomedsci.biomedcentral.com/articles/10.1186/s12929-020-00665-8))
251 V was first seen on 1/22/2020 and gradually increased its frequency. 
The paper claims that this mutation showed up on 1/22/2020 and rapidly
increased its frequency within 2 weeks.
We replicated the search with Virusurf and found that within 1/22/2020 already 7 sequences (now available from GenBank)
where collected with such mutation.

![example_chaw](images/example_chaw.png "example_chaw")

### Example 8 - Pachetti et al. P4715L mutation in the RdRp
[(Pachetti et al., 2020)](https://translational-medicine.biomedcentral.com/articles/10.1186/s12967-020-02344-6)
reports about a mutation located in gene N at position 28881nt, which is related to a double codon mutation,
inducing the substitution of two amino acids, namely 28881 (R to K) and (G to R).
We reproduce this on Virusurf 
by first looking for sequences that have two alternative amino acid changes in gene N (16 sequences found)
and then filtering only the sequences that have a nucleotide variation specifically in 28881 position. 

![example_pacchetti](images/example_pacchetti.png "example_pacchetti")

