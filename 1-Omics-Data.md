## Data Types vs. Methods

Omics research encompasses diverse methods that produces many types of data, with many methods generating similar kinds of data. To simplify the decision process for how to manage your data, here we provide guidance that is both data type-specific (*e.g., Where do I submit DNA sequence data?*) and method-specific (*e.g., Where do I submit metabarcoding sequences, taxonomy tables, and feature tables?*).  

</br>

## Repositories

Recommended destinations for different data types

</br>

**Table 1.** Suggested formats and destinations repositories for common environmental omics datasets. Please note that, although NOAA's Coral Reef Information System ([CoRIS](https://www.coris.noaa.gov/CoRIS)) is the preferred venue for archiving NOAA-funded coral reef data, all CoRIS submissions are handled by NCEI.

!! Note that some of these are metadata and can be moved to section 2

</br>

Data type | Data formats (non-exhaustive) | Repository
-- | -- | --
Station location and sampling metadata (CTD or underway sensor data, physicochemical or nutrient data, trawl data, etc.) | Tab-delimited text following MIxS, OADS, ESIP, or ISO standards. MIxS is preferred unless another metadata format is mandated (e.g., OADS for OAP-funded work). | [NCEI](https://www.ncei.noaa.gov/archive)
Locations of omics data ('big data'), feature observation tables and metadata, and analysis code (see below) | Tab-delimited text containing persistent identifiers for each dataset, such as Digital Object Identifiers (DOIs) or Persistent Uniform Resource Locators (PURLs) | [NCEI](https://www.ncei.noaa.gov/archive)
DNA reference sequences | GenBank format | [NCBI GenBank](https://www.ncbi.nlm.nih.gov/genbank/submit/)
DNA sequence data (amplicon, metagenomic, RAD-Seq) | Raw FASTQ | [NCBI SRA](https://www.ncbi.nlm.nih.gov/sra/docs/submit/)
Amplicon Sequence Variants | Reference FASTA | [NCEI](https://www.ncei.noaa.gov/archive)
RNA sequence data (RNA-Seq) | Raw FASTQ | [NCBI SRA](https://www.ncbi.nlm.nih.gov/sra/docs/submit/)
Functional genomics data (quantitative gene expression, ChIP-Seq, HiC-seq, methylation seq) | Metadata, processed data (e.g., raw read counts) raw FASTQ | [NCBI GEO](https://www.ncbi.nlm.nih.gov/geo/info/submission.html) (raw data submitted to NCBI SRA for you)
RNA transcript assemblies | FASTA or SQN file | [NCBI TSA](https://www.ncbi.nlm.nih.gov/genbank/tsa/)
Genome assemblies | FASTA or SQN file, optional AGP file to orient scaffolds | [NCBI WGS](https://www.ncbi.nlm.nih.gov/genbank/genomesubmit/)
Quantitative PCR data | Tab-delimited text | [NCEI](https://www.ncei.noaa.gov/archive)
Mass spectrometry data (metabolomics, proteomics) | Raw mass spectra, MZML, MZID | [ProteomeXChange](https://www.proteomexchange.org/), [Metabolomics Workbench](https://www.metabolomicsworkbench.org/)
Coral reef data | Tab-delimited text, HDF, or netCDF (less preferable) | [CoRIS](https://www.coris.noaa.gov/CoRIS) (via [NCEI](https://www.ncei.noaa.gov/archive))
Feature observation tables and feature metadata | BIOM (HDF5) format (feature observation tables), tab-delimited text (feature metadata) | [NCEI](https://www.ncei.noaa.gov/archive) (size permitting), [Zenodo](https://zenodo.org/), or [Figshare](https://figshare.com/)
Reference database | FASTA (sequences) and TSV (taxonomy) | [Zenodo](https://zenodo.org/) or [FigShare](https://figshare.com/) or [Dryad](https://datadryad.org/stash)
Analysis code | Commented code and Jupyter notebooks | GitHub (optionally archived on [Zenodo](https://zenodo.org/) or [FigShare](https://figshare.com/) or [Dryad](https://datadryad.org/stash))
Figure code   | Commented code for recreating figures (R, etc) | GitHub (optionally archived on [Zenodo](https://zenodo.org/) or [FigShare](https://figshare.com/) or [Dryad](https://datadryad.org/stash))

</br>
</br>

Notes on data formats:

* Tab-delimited text files should contain a single row at the top containing column headers. Column headers should be written in camelCase or with_underscores (no spaces) with units included in the column headers.
* Tab-delimited text files can be created as Microsoft Excel or Google Sheet files, edited, and then saved as tab-delimited text (.txt, Excel) or tab-separated values (.tsv, Sheets), which are the same except for the extension.

</br>

## Storage & Backup

Best practices for storage and backup of 'omics data should ensure that the data files are associated with their metadata and backed up securely.

</br>

### Raw data

Upon receipt of raw sequencing data, FASTQ files should be immediately stored in two locations (e.g., a local drive for analyses and on the NOAA Google Drive). The location of these files and their [metadata](https://github.com/aomlomics/omics-data-management/wiki/2-Metadata-&-Environmental-Data) (e.g., file name, associated project, sequence submission date) should be recorded on a Google Spreadsheet. This spreadsheet should be backed up on a regular basis by downloading it as a tab-delimited file and saving to an external drive. 

Storage locations of raw sequence data should have a regularly scheduled backup plan (e.g., RAID on server drives, external backup of Google Drive).

</br>

### Intermediate and processed data files

Depending on your 'omics method, you will generate various types of intermediate and final processed files. For files produced by analyses that are computationally or time-intensive (e.g., trimmed FASTQ files, ASVs, assembled RADseq loci), it is a good idea to backup them up in a second location until the project is completed or the files are uploaded to a repository such as Dryad, Zenodo, or Figshare.


</br>

## Archiving and cross-linking

All NOAA ‘omics projects that are eligible for NCEI should include a project submission to the [National Centers for Environmental Information (NCEI)](https://www.ncei.noaa.gov/), and provide a metadata file locating where all products of that project have been submitted. This file should be tab-delimited with a description of the data and a link to a persistent digital object identifier (DOI) or NCBI accession number. This file should include include links to all raw data, metadata, data analysis products, and code used for the ‘omics project, including a self-referential link to the NCEI project submission where the metadata file is found. 

This NCEI accession number can be cross-listed in other repositories containing the project's data. For example, you can provide a link to the NCEI project in the "Related Resources" section of an NCBI BioProject.

An additional organized and accessible data archive can further support reproducibility of a project. This archive can be hosted on Figshare, Dryad, or Github and archived with Zenodo. It should include cross-listed repository links or files for all raw data, metadata, data analysis products, code, and any research products (manuscripts, figures, ect.). Optionally, it can also include details on lab or field protocols.  

The [AOML ’Omics](https://github.com/aomlomics/) GitHub organization contains the repository [Datasets](https://github.com/aomlomics/datasets) that lists the datasets generated by AOML ’Omics and links to the primary data location (BioProject, ProteomeXchange, or NCEI). It can be viewed as a [GitHub Page](https://aomlomics.github.io/datasets/), which is more user-friendly than a repository page. ’Omics users can edit the README.md file (containing the table of datasets) directly from a web browser (command-line Git is not required).
