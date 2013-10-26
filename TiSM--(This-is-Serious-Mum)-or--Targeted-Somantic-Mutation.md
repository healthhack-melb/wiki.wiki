Team project template
============

Our researcher friend [Dr. Robyn A. Lyndley](http://au.linkedin.com/pub/robyn-a-lindley/8/677/b66/) has a problem with automation of, having enter and manage patient records with mutation data and creating comparison frameworks within the TSM Test approach presented in her paper published in [Cancer Genetics Journal](http://www.cancergeneticsjournal.org/article/PIIS2210776213000690/abstract) Volume 206, Issue 6 , Pages 222-226, June 2013

***

**The importance of codon context for understanding the Ig-like somatic hypermutation strand-biased patterns in TP53 mutations in breast cancer**

Robyn A. Lindley

Cancer Genetics 1 June 2013 (volume 206 issue 6 Pages 222-226 DOI: 10.1016/j.cancergen.2013.05.016) 

***



HealthHack Team name & bio
-----

Team Lead - [Leon-Gerard Vandenberg](http://www.linkedin.com/in/leongvandenberg/) at leon.g.vandenberg@gmail.com   CXO -Silicon Valley experience -see http://about.me/LGVandenberg

* eakmeemana@gmail.com   Eric Akeemana  (.NET, ...
* william.a.dahl@gmail.com   William Dahl (Excel, SQL Server, Testing)
* chow.ruijie@gmail.com   RJ Chow (...)
* psgope@gmail.com   Partha Sarathi Gope (Molecular Biologist)
* duy.q.vu@gmail.com   Duy Vu (R...
* perryn.fowler@gmail.com   Perryn Fowler (Progammer...

Melville Diagnostics P/L	_Executive_		
* CSO/CEO/Founder [Dr. Robyn A. Lyndley](http://au.linkedin.com/pub/robyn-a-lindley/8/677/b66/) at robyn@melvilleanalytics.com
* CFO [Remco Marcelis](http://au.linkedin.com/in/remcomarcelis) at remco@marcelis.com.au

The Problem
----------

TSM Test has been presented in her paper and validated by Dr. Lyndley manually dealing with Genomic Data available from COSMIC and entered into Excel and manually performing various tabulations, codon manipulations and performing statistical tests on condon.

The Solution
-----------

The TiSIM team for Robyn uses a combination of file handling & string manipulation routines to manage and pre-process, error check, then manipulate CSV Files downloaded directly from COSMIC database and add Codon data from retrieved cDNA structures (per Gene) also from [COSMIC - Catalog of Somantic Mutations in Cancer](http://cancer.sanger.ac.uk/cancergenome/projects/cosmic/) using FTP service from COSMIC


Application/Relevance
-------
Melville Diagnostic's TSM Test identifies the protein source of mutations using a proprietary

Targeted Somatic Mutation (TSM) test as per  [Cancer Genetics Journal](http://www.cancergeneticsjournal.org/article/PIIS2210776213000690/abstract)

TSM Test is a Novel genetic algorithm to discover and expose mutation data and DNA sequence(s) to identify the proteins that are the likely cause of the mutations which result in High level of specificity for all cancer tissue types for industry clinicians, pathologist, gene therapist, oncologist, etc 

Datasets
-------
The exported sheets are updated with each COSMIC release, the file can be found here : ftp://ftp.sanger.ac.uk/pub/CGP/cosmic/data_export/CosmicCompleteExport_v[xx]_[release date].tsv.gz. 
**This file contains all the samples analysed for every gene in COSMIC found with/without mutation.**

ftp://ftp.sanger.ac.uk/pub/CGP/cosmic/
-> fasta.tgz

**Restrictions/Data Sharing:**

**Code of Access**
COSMIC Data sharing policies will only be sustainable if researchers and users of this demonstration commit to:

* conducting appropriate research
* protecting the confidentiality of managed access data sets
* carefully communicating research results
* respecting rights to first publication and to acknowledgement
* sharing, in turn, resulting data and analysis with the research community

Links
-----

+ Link to [TiSIM github repository](https://github.com/perryn/tism)
+ Link to [running examples](http://example.com) where appropriate

Tech stack
------

+ Tech X
+ Tech Y

Tradeoffs/analysis
-----

What went well, what would you have done better?

Future functionality
--------

What do you want to do next?