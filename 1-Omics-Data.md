## Data Types vs. Methods

Omics research encompasses diverse methods that produces many types of data, with many methods generating similar kinds of data. To simplify the decision process, here we provide guidance that is both data type-specific (*e.g., Where do I submit DNA sequence data?*) and method-specific (*e.g., Where do I submit metabarcoding sequences, taxonomy tables, and feature tables?*).

## Repositories

Recommended destinations for different data types

**Table 1.** Suggested formats and destinations repositories for common environmental omics datasets. Please note that, although NOAA's Coral Reef Information System ([CoRIS](https://www.coris.noaa.gov/CoRIS)) is the preferred venue for archiving NOAA-funded coral reef data, all CoRIS submissions are handled by NCEI.

Data type | Data formats (non-exhaustive) | Repository
-- | -- | --
Station location and sampling metadata (CTD or underway sensor data, physicochemical or nutrient data, trawl data, etc.) | Tab-delimited text following MIxS, OADS, ESIP, or ISO standards. MIxS is preferred unless another metadata format is mandated (e.g., OADS for OAP-funded work). | NCEI
Locations of omics data ('big data'), feature observation tables and metadata, and analysis code (see below) | Tab-delimited text containing persistent identifiers for each dataset, such as Digital Object Identifiers (DOIs) or Persistent Uniform Resource Locators (PURLs) | NCEI
DNA reference sequences | GenBank format | NCBI GenBank
DNA sequence data (amplicon, metagenomic, RAD-Seq) | Raw FASTQ | NCBI SRA
RNA sequence data (RNA-Seq) | Raw FASTQ | NCBI SRA
Quantitative PCR data | Tab-delimited text | NCEI
Mass spectrometry data (metabolomics, proteomics) | Raw mass spectra, MZML, MZID | ProteomeXChange, Metabolomics Workbench
Coral reef data | Tab-delimited text, HDF, or netCDF (less preferable) | CoRIS (via NCEI)
Feature observation tables and feature metadata | BIOM (HDF5) format (feature observation tables), tab-delimited text (feature metadata) | NCEI (size permitting), Zenodo, or Figshare
Analysis code | Commented code and Jupyter notebooks | GitHub (optionally archived on Zenodo or FigShare)

Notes on data formats:

* Tab-delimited text files should contain a single row at the top containing column headers. Column headers should be written in camelCase or with_underscores (no spaces) with units included in the column headers.
* Tab-delimited text files can be created as Microsoft Excel or Google Sheet files, edited, and then saved as tab-delimited text (.txt, Excel) or tab-separated values (.tsv, Sheets), which are the same except for the extension.

## Storage & Backup

Best practices for data storage and backup

## Method-specific Guidance

* Targeted quantitative surveys (QPCR, ddPCR...)
* Amplicon datasets (environmental DNA/RNA, metabarcoding, microbiome/microbial 16S surveys, functional gene surveys, RFLP(?)...)
* Eukaryote genomics (genome skimming/resequencing, RAD-seq, microsatellites, mitochondrial genomes, population genomics...)
* Eukaryote transcriptomics (RNA-seq)
* Microbial (meta)genomics (MAG/SAG, genome assemblies)
* Microbial (meta)transcriptomics (RNA-seq)
* Proteomics/Metabolomics
* Epigenetics (methylation...)