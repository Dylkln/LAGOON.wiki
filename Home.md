# Welcome to the Wiki

I designed this workflow to treat a large set of protein sequences with their associated annotations using a sequence similarity network.

A sequence similarity network (SSN) allows to visualize relationships among protein sequences. In SSNs, the most related proteins are grouped together in clusters. The generation of a SSN involves two steps. First, a set of sequences to analyze is chosen, and an all-by-all blastp is performed to determine, for each pair of sequences in the dataset, their similarity as a consideration of their relatedness. The second step involves filtering the sequences into clusters, based on a similarity threshold that is user defined.

This tool was originally designed to analyze the transcriptomes of [METdb](http://metdb.sb-roscoff.fr/metdb/)

It will perform several jobs including :

* CAT : Concatenates your fasta files provided in input.
* DIAMOND_DB : Creates a diamond database using [diamond](https://github.com/bbuchfink/diamond).
* DIAMOND_BLASTP : Performs a blastp on the sequences using [diamond](https://github.com/bbuchfink/diamond).
* DISTRIBUTION : Creates several distribution graphs based on the number of alignment per overlap percentage, identity percentage and e_value. These graphs can be used to adjust your filtration parameters based on your data and the alignments retrieved from blastp.
* FILTER : Filters the diamond output based on chosen overlap, identity and e_value parameters.
* DIAMOND2GRAPH : Converts the diamond output into an Igraph-python input
* ATTRIBUTES : Associates every attribute to the sequence ID.
* VERTICES : Associates every attribute to the vertice file.
* NETWORK : Creates the sequence similarity network and extracts results (abondance matrix, homogeneity score, percentage of each wanted attribute by connected component).

This method demands two inputs :

* one or several fasta files containing protein sequences
* one or several annotation files (these annotations can be of a wide range, from structural annotation, to taxonomy. There are no limits).

I invite you to go on the [data example page](https://github.com/Dylkln/EGmnhn/wiki/3.-Data-Example) of this wiki to learn more about what kind of data you can use for this workflow.

The analysis of your data will output several files including :

* Several graphs of distribution
* Diamond blastp alignment
* Diamond blastp alignment filtered by overlap / identity / e_value
* Sequence similarity network in graphml format
* Abondance Matrix of the attributes you chose
* Homogeneity score of the attributes you chose
* Percentage of each attributes you chose by connected component

I invite you to go on the [result example page](https://github.com/Dylkln/EGmnhn/wiki/4.-Result-Example) of this wiki to learn more about the results