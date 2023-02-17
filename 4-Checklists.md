Below are detailed data management guidlines for common 'omics use cases at NOAA. These scenarios are broadly separated into "environmentally-referenced" data and "experimental work".

Timeline of steps: use this metadata template (which types of metadata do you have?), instructions to create project on repository, upload, ...

### Template (each checklist should contain):
* Metadata standard(s) & requirements
* Metadata template/example
* Metadata repo
* Data standard(s) & requirements
* Data example
* Data repo
* (Meta)data availability statement

</br>

### Environmentally-referenced (surveys, mesocosoms)

#### Targeted quantitative surveys (qPCR, ddPCR...) [ZACK this is very much a work in progress and should involve a full detailed discussion with Ole Shelton, Kim Parsons, and Krista Nichols (this should have been done before attempting to summarize this information)]
* **Metadata standard(s) & requirements**
Currently there are no U.S. based required metadata standards or requirements for qPCR efforts. However, there are a series of best practices and guidelines including, but not limited to:
    1. [Abbot et al. 2021](https://westernregionalpanel.org/wp-content/uploads/2021/04/Canada_eDNAGuidanceDoc.pdf) from the Canadian Science Advisory Secretariat 
     2. [Hays et al. 2022](https://link.springer.com/article/10.1208/s12248-022-00686-1) American Association of Pharmaceutical Scientists Workshop
     3. [Sanders et al. 2018](https://www.sciencedirect.com/science/article/pii/S2214753517302097)
     4. [Langlosi et al. 2021](https://onlinelibrary.wiley.com/doi/full/10.1002/edn3.164)
     
   Recommended minimum information to be included from Abbot et al. 2021:
  
  
   Sampling metadata | Description
    -- | -- 
    Species targeted | Provide common name, Latin name, and taxonomic identifier of the species targeted by the study. Taxonomic identifier should ideally conform to NCBI taxonomy although alternatives Barcode of Life Data System [BOLD](http://www.boldsystems.org/), Global Biodiversity Information Facility [GBIF](https://discourse.gbif.org/t/understanding-gbif-taxonomic-keys-usagekey-taxonkey-specieskey/3045), World Registry of Marine Species [WORMS](https://www.marinespecies.org/aphia.php?p=taxdetails&id=1). **NOTE**  Taxonomy may not align between taxonomic identifiers and databases. Caution is advised.
    Study Objectives | Provide reasion for conducting single species targeted analayses
    Geographic location | GPS coordinates of sample locations following MIxS, OADS, ESIP, or ISO standards. For species of concern/masking of location data, provide the general description of the study area.
    Sampling data | Dates for individual sampling following MIxS, OADS, ESIP, or ISO standards
    Sample depth | depth of sample (in meters)
    Sample type | Indidcate substrate sampled
    Geographic location/region | broad units that describe the geographic area and/or contect of the study
    Sites | physical places where samples have been collectively; should be realtively independent of each other
    Stations | spatially distinct sampling locations within a site (i.e. spatial replicates)
    Field sample replicates | also known as biological replicates are separate sample units collected as close as possible to the same point in space and time, storeed in separate containers, and analyzed independently
    Technical qPCR replicates | distinct qPCR reactions from the same DNA extract
    Technical filter replicates | splits of filters (e.g. half of a filter) that are tested separately
    Environmental metadata | following MIxS, OADS, ESIP, or ISO standards
  
  
  
    
    Sampling metadata | Description
    -- | -- 
  Equipment & Protocol used | description of sampling equipment used to collect the data, include link to permanent and stable archive of associated procotol. Protocols should include 1) equipment used for sample collection in the field, 2) field sample processing including filter type, pore size, diameter, manufacturer product number, number of filters used, etc. 3) preservation method including preservative, 4) DNA extraction protocol, 5) lab  protocol (See Better Biomolecular Ocean Practices [BeBOP](https://github.com/BeBOP-OBON/0_protocol_collection_template) for examples of detailed protocols). Information should be fully reproducible from description and details.
    Volume/Weight of sample collected | include units of sample volume/weight
    Negative Controls | include information on field blanks, extraction blanks, PCR blanks, non tempalte controls, etc.
    Positive Controls | include information on positive controls (gblocs, exogenous DNA, tissue, etc.) both standards as well as spike-in controls
    Storage time | include information on time between sample collection and processing
  
  
* **Metadata template/example**
Example is from NWFSC Hake qPCR eDNA project, specifically [Shelton et al. 2022](https://github.com/nwfsc-cb/eDNA-Hake-public)

  Metadata type | Link
    -- | -- 
    CTD data | https://github.com/nwfsc-cb/eDNA-Hake-public/blob/main/Data/qPCR/CTD_hake_data_10-2019.csv
    Sample metadata | https://github.com/nwfsc-cb/eDNA-Hake-public/blob/main/Data/qPCR/Hake%20eDNA%202019%20qPCR%20results%202021-07-15%20sample%20details.csv
    
* **Metadata repo**

* **Data standard(s) & requirements**
* **Data example**


Metadata type | Link
    -- | -- 
    Standards data | https://github.com/nwfsc-cb/eDNA-Hake-public/blob/main/Data/qPCR/Hake%20eDNA%202019%20qPCR%20results%202020-01-04%20standards.csv
    qPCR data | https://github.com/nwfsc-cb/eDNA-Hake-public/blob/main/Data/qPCR/Hake%20eDNA%202019%20qPCR%20results%202021-01-04%20results.csv
   
   
* **Data repo**
* **(Meta)data availability statement**

#### Amplicon datasets (environmental DNA/RNA, metabarcoding, microbiome/microbial 16S surveys) [LUKE]

Amplicon or metabarcoding studies involve the collection of community DNA (e.g., filtration or precipitation of microbial or environmental DNA), extraction of that DNA, PCR amplification using primers for a particular genetic locus, and DNA sequencing (e.g., Illumina MiSeq or NovaSeq). Samples are typically collected from the environment and will be associated with environmental parameters that are important for interpretation of the DNA sequence data. In addition to this sample metadata, preparation metadata (e.g., about DNA extraction), sequencing metadata (e.g., about primers and PCR conditions), data processing metadata (e.g., how sequences were denoised and assigned taxonomy), and feature metadata (e.g., taxonomic assignments) will also be helpful for use and reuse.

* Metadata standard(s) & requirements
* Metadata template/example
* Metadata repo
* Data standard(s) & requirements
* Data example
* Data repo
* Reporting of methods
    - Primer sequences
    - PCR conditions
    - Sequencing center
    - Sequencing technology
* Reporting of (meta)data availability
    - "Raw sequences were deposited in the NCBI Sequence Read Archive and sample metadata was deposited in NCBI BioSample, both accessible with BioProject ID XXX. Processed feature (ASV) tables, ASV sequences, and ASV taxonomy tables were deposited to Zenodo with DOI XXX."

#### Other (functional gene surveys, RFLP(?)...)

</br>

### Experimental work (lab-based)


#### Eukaryote genomics (WGS, genome skimming/resequencing, microsatellites, population genomics, RAD-seq...) [KATHERINE]


#### Functional genomics (transcriptomics-RNA-seq, epigenetics-methylation) [KATHERINE]

Functional genomics data (e.g., quantitative gene expression from RNAseq, chromatin ChIP-Seq, HiC-seq, methylation seq) often have unique associated metadata, such as the experimental treatment, strain or population of origin, tissue type, or sampling time point. These metadata are critical for interpreting the results of a functional genomics study in a broader context. These data types are also characterized by processed data files that represent the function of interest (e.g., a matrix of gene expression counts, genomic location of methylated sites per sample). The [NCBI Gene Expression Omnibus (GEO)](https://www.ncbi.nlm.nih.gov/geo/) repository is designed to associate raw data, processed data files, and relevant metadata for a specific study in an archived and accessible manner.

* Metadata standard(s) & requirements
    * https://genome.ucsc.edu/ENCODE/protocols/dataStandards/ENCODE_RNAseq_Standards_V1.0.
    * https://faircookbook.elixir-europe.org/content/recipes/interoperability/transcriptomics-metadata.html
https://www.fged.org/projects/minseqe/
* Metadata template/example
* Metadata repo
* Data standard(s) & requirements
* Data example
* Data repo
* (Meta)data availability statement

#### Microbial (meta)transcriptomics (RNA-seq) [LUKE]





#### **Proteomics [RACHAEL]**

Proteomics datasets often are multifaceted and have various types of metadata associated with them. A consortia ([ProteomeXchange](https://www.proteomexchange.org/)) was formed including major proteomics databases to ensure standards for data submission and access to a variety of archival resources. The most inclusive resource (i.e. can accept raw MS or sequence data, metadata, and 'other' files) is [PRIDE](https://www.ebi.ac.uk/pride/). 

* *Metadata standard(s) & requirements*
* *Metadata template/example*
    1. Some examples of metadata associated with Proteomics data are: 
        * Experimental description 
        * Instruments used
        * Protein modifications
        * Gel images
        * Additional assays performed (i.e. nutrient assays)

* *Metadata repo*
    1.  Main repo is [PRIDE](https://www.ebi.ac.uk/pride/)
    2.  Other options can be found on the ([ProteomeXchange](https://www.proteomexchange.org/)) website.

</br></br></br>

* *Data standard(s) & requirements*

* *Data example*
    1. Some examples of raw Proteomics data are: 
        * MS data
        * Sequencing data

* *Data repo*
    1. Main data repo is [PRIDE](https://www.ebi.ac.uk/pride/)
    2. Sequence data is often uploaded to [MassIVE](https://massive.ucsd.edu/ProteoSAFe/static/massive.jsp) 
    3. Other options can be found on the ([ProteomeXchange](https://www.proteomexchange.org/)) website.

* *(Meta)data availability statement*


#### Metabolomics [RACHAEL]

* *Metadata standard(s) & requirements*
* *Metadata template/example*
* *Metadata repo* 
</br></br></br>
* *Data standard(s) & requirements*
* *Data example*
* *Data repo*
* *(Meta)data availability statement*


#### DNA reference sequences (plastids/mitogenome) [SEAN]

#### Microbial (meta)genomics (MAG/SAG, genome assemblies) [SEAN]

</br>

## Omics Data (OLD DECISION TREE)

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
 - details about ProteomeXChange, [Metabolomics Workbench](https://www.metabolomicsworkbench.org/data/DRCCDataDeposit.php)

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

