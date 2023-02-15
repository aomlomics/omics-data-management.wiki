## Omics Data 

'Omics data here refers to raw and processed **biological** datasets derived from genomics, metagenomics, metatranscriptomics, proteomics, metabolomics, epigenomics, or high-throughput amplicon sequencing. For small-scale DNA reference sequences or quantitative PCR data, go to [here].

**1. Do you have high-throughput sequencing reads in FASTQ or FASTA format that should go to NCBI SRA?**

No: You do not need to submit anything to NCBI. Go to [Question 2](#Q2). 

Yes: Create an NCBI account if you do not have one. Continue to Question 1a.
 
**1a. Do you have functional genomics data (quantitative gene expression from RNA-seq or microarray, ChIP-Seq, HiC-seq, methylation profiling, [see here for full list](https://www.ncbi.nlm.nih.gov/geo/info/faq.html#what))?** 

No: Continue to [1b](#1b).

Yes: You should submit your raw and processed sequence data, as well as required metadata, to [NCBI Gene Expression Omnibus (GEO)](https://www.ncbi.nlm.nih.gov/geo/info/seq.html), which will automatically submit the raw data to NCBI SRA. 
- Details

**1b. Submit your sequencing data to NCBI SRA.**<a name="1b"></a>
Log into NCBI and follow these steps:
  - Create a BioProject for your project. This will produce a webpage that describes your project. All of your project data will be nested within this BioProject.
  - Create a BioSample for each of your samples, nested under your BioProject. Each BioSample is a unique biological sample with associated environmental data. A given BioSample can have multiple data types/files associated with it.
  - more. 
  -continue on to Question 1c.

**1c. Did you assemble your reads into a transcriptome, genome, or metagenome-assembled genomes (MAGs)?**

No: go to [Question 2](#Q2).

Yes: 
* RNA transcript assembles should be submitted to NCBI TSA.
  - details
* Organismal genome assemblies should be submitted to NCBI WGS.
  - details
* MAGs can be submitted to NCBI WGS following their [metagenome guidelines](https://www.ncbi.nlm.nih.gov/genbank/metagenome/). However, if your MAGs are > 95% complete and >5% redundant you may prefer to submit to the DOE/JGI's [Integrated Microbial Genomes (IMG)](https://img.jgi.doe.gov/) repository to obtain gene annotation results, and then submit to NCBI with the IMG gene annotations.
  - details

**1d. Do you have feature observation tables? 

No: go to [Question 2](#Q2).

Yes: 
 - Details on submitting feature data.
 - Now go to [Question 2](#Q2).

**2. Do you have mass spectrometry data (metabolomics, proteomics)?**<a name="Q2"></a>

No: Go to next data type sections.

Yes:
 - details about ProteomeXChange, Metabolomics Workbench

## DNA reference sequences or qPCR data

**3. Do you have DNA reference sequences ([3a](#3a)) or qPCR quantification data ([3b](#3b))?**

**3a.** Submit your DNA reference sequences to NCBI Genbank.**<a name="3a"></a>
 - Details. 

**3b.** Submit your qPCR data to NCEI.**<a name="3b"></a>

## Metadata and Environmental Data

**4. Did you generate NOAA-related ocean, atmosphere, or climate data that should go to NCEI?**

* No: Do XXX.
* Yes: Do XXX.

## FAIR Data Principles

**Do your uploaded datasets have persistent identifiers (e.g., DOIs, PURLs)?**

* No: Why not? Persistent identifiers are highly recommended to trace your data.
* Yes: Cross-list your DOIs by doing XXX.