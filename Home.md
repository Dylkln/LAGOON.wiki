# Welcome to the Wiki

I designed this workflow to treat large set of protein sequences with their associated annotations using a sequence similarity network. 

It will perform several jobs including :

* CAT : Concatenate your fasta files provides in input
* DIAMOND_DB : Create a diamond database using [diamond](https://github.com/bbuchfink/diamond)
* DIAMOND_BLASTP : Perform a blastp on the sequences using [diamond](https://github.com/bbuchfink/diamond)
* DISTRIBUTION : Create several distribution graphs based on the number of alignment per overlap percentage, identity percentage and e_value. These graphs can be used to adjust your filtration parameters based on your data and the alignments retrieved from blastp

This method demands two inputs :

* one or several fasta files containing protein sequences
* one or several annotation files (these annotations can be of a wide range, from structural annotation, to taxonomy. There is no limits).

I invite you to go on the [data example page](https://github.com/Dylkln/EGmnhn/wiki/3.-Data-Example) of this wiki to learn more about what kind of data you can use for this workflow.

The analysis of your data will output several files including :

* Several graphs of distribution