Welcome to the deltaBS wiki!

# Getting started

Download the source code, then follow the instructions below to get started:

To run, you need to have HMMER3 installed (http://hmmer.janelia.org/), and you need BioPerl (http://bioperl.org/INSTALL.html). DeltaBS also requires the follow modules: Statistics::Distributions, Data::Dumper, and Getopt::Long. These can be installed via CPAN.

You also need to download the Pfam HMM collection from ftp://ftp.ebi.ac.uk/pub/databases/Pfam/current_release (we use Pfam-A.hmm). When running deltaBS, the option -hp specifies the path to HMMER3, and -hd specifies the directory that the Pfam HMMs have been dowloaded to. Note you may also use your own HMM library, if you so choose.

Once you have installed the Pfam HMMs, name the file deltaBS.hmmlib. hmmpress must be used once to prepare the HMM database for use:

    hmmpress deltaBS.hmmlib

