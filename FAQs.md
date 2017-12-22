# Why does the output page remain blank?

In case your sequence was not uploaded in proper FASTA format, the output page will remain blank or look like this:

[[https://github.com/PielLab/transator-wiki/blob/master/fig7.png]]

# How can I convert my data into proper fasta format?

You can convert your data into proper FASTA format using e.g. 
[MultiFasta Builder](http://www.dnabaser.com/help/tools-converters/MultiFASTA%20Builder/index.html)
(batch conversion), [ReadSeq at EBI](http://www.ebi.ac.uk/Tools/sfc/readseq/) or [ReadSeq at NIH](http://www-bimas.cit.nih.gov/molbio/readseq/).

# Why is no structure displayed and how can I solve this problem?

Possible reasons for this error message might be:

* The file you uploaded is not in proper fasta format.
* The uploaded file might not contain all PKS enzymes (some clades require modules upstream for cyclization or rearrangements)
* The order of PKS enzymes is not co-linear with the gene cluster architecture.
* A KS in the middle of the PKS was annotated into a starter ketide clade.
* A shifted double bond upstream of a canonical double bond was predicted.
* Multiple, sequential NRPS modules are not supported.
* TransATor encountered as yet unpredictable biochemical novelty.
* Module architectures that are not part of the termination rule training set.

You might be able to solve the problem by:
* (Re)-converting your sequence into proper fasta format.
* Uploading the complete PKS sequence.
* Reorganizing the order of PKS enzymes in your fasta file with the help of the annotation panel
* Removing the module(s) that cause(s) the error(s) and resubmitting your sequence

