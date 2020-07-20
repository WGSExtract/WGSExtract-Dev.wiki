# WGS Extract Developers
The focus here is on managing the development and release process of the **WGS Exract** tool. Not to support the user with tutorials and releases as delivered to them. See the [Github.io Wiki](https://github.com/WGSExtract/WGSExtract.github.io/wiki) page for that.

**WGS Extract** started life as a single Python script file to extract [Genetic Genealogy](https://h600.org/wiki/Genetic+Genealogy) files from 30x WTC WGS BAM files by running bioinformatic tools in custom-generated shell scripts.  The biggest effort and contribution in that early release though was in creating [Microarray Format Files](https://h600.org/wiki/Microarray+File+Formats) from the BAM that could be imported to the wide-array of tools available.  The code has since grown, been refactored, and been modularized to provide a wider range of support.  But the overall goal remains. To make simple, push-button work out of manipulating the test results to get needed files for other [Genetic Genealogy](https://h600.org/wiki/Genetic+Genealogy) tools. As many of the same processes are employed to prep for health analysis, the tool has found use there as well.

The base is still mainly a Python program.  But it relies heavily on access to the bioinformatic tools that do the main work.  Initially as sub-process calls to custom shell scripts.  But eventually to direct API calls to the compiled libraries. 

If [Bioconda](https://bioconda.github.io/) supported the Win10 platform, **WGS Extract** could easily be a loadable PIP script. But as they do not, we have the complexity of installing local environments consisting of compiled binary packages, JAR (Java Virtual Machine programs) and even other Python libraries of functionality. Effort often hidden in the Bioconda environment. While the bioinformatics community is almost exclusively Unix and Apple product based; the DTC market served by the tests available are more predominantly Microsoft Windows based. Hence the need and focus on that platform as a primary support area. Solutions just do not exist there.

The [WGS Extract Historical Release](https://github.com/WGSExtract/WGSExtract-Historical) consisted of a ZIP archive of the Python scripts, some JAR files, and a complete Win10 release of ported bioinformatic, Unix, and Python environment tools.  Also included were large blobs of the **Reference Genomes**, **liftover** file and various **template files** (both for Haplogrep and the microarray processor already mentioned).  These large blobs can not be stored on GitHUb due to size restrictions with non-commercial accounts. But they are not items, in the long run, you want the tool to be distributing (as versions can get old quickly).  So with initiating this GitHub repository for multi-developer, simultaneous support, we are working to make all such blobs be either grabbed by shell installers or by the python code itself at runtime. The blob size has never exceed 5GB and so is much smaller than the files being manipulated by the tool.

## Code Modules
With this new release here, the code has been modularized.  Not fully object oriented as one might hope.  But at least more separable.  Here are the defining modules and their separate description pages:
* **Settings**: a common technique to aid in developing global program variables in a non-object-class way.  This avoids inefficiencies in additional indirect references and method calls.  The idea is to have a single file with all the needed globals defined that are then imported into every other module that needs them. The module is imported as "wgse" so all the globals are named (scoped) as wgse.nnnnnn where nnnnnn is the name of the global. Global class instances are then assigned to globals in this structure as well (e.g. wgse.BAM which is a BAM File sample class instance).
* **Utilities**
* **Command Processor**
* **MainWindow**
* **BamFiles** (aka sequencer output sample)
* **ReferenceGenomes**
* **Microarray / Aconv**
* **Liftover** (HG38toHG19)
* **Main Call** (WGSExtract itself)

## Code reference modules
The following are modules borrowed from others and used here:
* 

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
