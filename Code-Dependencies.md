## Code Dependencies
The following are modules, often as binary executables, that the tool depends on finding in its run environment
* **HTSlib, Samtools, Bcftools** and related. (note: if Bioconda supported Win10, we could utilize PySAM and similar tools to call these directly from within Python and not worry about creating and managing shell script calls to the tools.)
* **GATK**: not yet utilized
* **Burrows-Wheel Aligner (BWA)**: not yet utilized
* **Haplogrep**: A JAR distributed program for taking a mitochondrial FASTA file, determining the variants, and mapping it to the 20xx mitochondrial phylogenetic tree.
* **yLeaf**: a python, stand-alone program for taking a BAM (or FASTQ) file, calling Y variants, and then matching the variants to a stored library of the ISOGG 2019 Tree haplogroup SNPs.
* **Integrated Genomic Viewer (IGV)**: not yet utilized
* **Python PIP**: Panda, Numpy, 
* **Python3 environment**:
* **Java RE**: 
* **BASH and related Unix utilities**