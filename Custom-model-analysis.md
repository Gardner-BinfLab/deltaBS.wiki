# Basic concept

For custom model analysis, first we need to build custom HMMs for all proteins possible in our query proteome. Some won't be represented in the Uniref90 database, and for our analyses we exclude these proteins from custom analysis, however you could simply build a custom HMM based off the query protein sequence in these cases, if you prefer. This choice would depend on the context of your question - whether it is OK for results to be biased towards giving your query proteome functional calls and your comparator a loss-of-function call. 

For each protein in the query proteome, we search it against Uniref90 to find possible homologs. These hits are then filtered by sequence identity to exclude those that are too dissimilar. HMMs are built off the aligned hits to each protein. 

Both proteomes are then searched against these custom HMM databases using hmmsearch. Scores for matches of proteins to the appropriate model are then extracted. Any ortholog pairs that have not been scored by custom models are then searched against domain models in Pfam in a classic Pfam-based workflow. 

## Workflow

    # run query proteome against Uniref90 to find similar sequences
    ./runjackhmmer.pl [Uniref directory] [proteome]

    # filter hits for each sequence to remove any that are less than 40% identical
    ./runpercentID.pl

    # align filtered hits
    ./runmafft.pl

    # build HMMs from aligned sequences
    ./runhmmbuild.pl
    # collate all models into one hmm file than prepare this file for use
    cat *.hmm > models.hmm
    hmmpress models.hmm

    # run hmmsearch on query proteomes
    hmmsearch --tblout [query name].search models.hmm [proteome file name]

    # collate scores from hmmsearch results
    ./parsecustomscores.pl [ortholog list] [directory with hmmsearch results in it]

    # run DBS using Pfam models on the remainder of sequences that didn't have a custom model
    ./deltaBS_fasta.pl -f1 [reference proteome] -f2 [comparator proteome] -ol no_cust_score.txt -o [output directory] -hp [path to where hmmer pakage is kept] -hd [Pfam model directory] -t /tmp