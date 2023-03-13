**While the templates below provide some information on metadata formatting and support the minimum metadata required for submission to NCBI, we provide additional formatting guidance and recommended custom metadata fields on the [Metadata page](https://github.com/aomlomics/omics-data-management/wiki/3-Metadata-Guidelines#metadata-formats-and-custom-fields).**

# DNA/RNA sequence data
## Sample metadata templates
Genome Standards Consortium MIxS templates are the standard for sample metadata, which includes information about the primary sample: when it was collected (e.g., date and time), where it was collected from (e.g., latitude, longitude, elevation/depth, site name, country, etc.), what kind of sample it was (e.g., soil, seawater, feces), and the properties of the environment during collection (e.g., temperature, salinity, pH) or experimental condition (e.g., experimental or control, disease state) from which the sample was taken. 

NCBI provides a [useful link](https://submit.ncbi.nlm.nih.gov/biosample/template/) to download sample metadata templates (aka 'packages') based on your sequence data type and sample environment. These templates will be appropriate for the majority of NOAA 'Omics projects that generate DNA/RNA sequence data, and can be used to **generate NCBI BioSamples**. A guide to choosing the right metadata package given your 'omics data type is below:  

**Table 1.** Suggested MIxS templates for common environmental omics datatypes.

| Data type | Description | Metadata package |
|---|---|---|
| amplicon survey | Use for any type of marker gene sequences, eg, 16S, 18S, 23S, 28S rRNA or COI obtained directly from the environment, without culturing or identification of the organisms. | MIMARKS Survey |
| metagenome | Use for environmental and metagenome sequences. | MIMS Environmental/Metagenome |
| metagenome-assembled genome | Use for metagenome-assembled genome sequences produced using computational binning tools that group sequences into individual organism genome assemblies starting from metagenomic data sets. | MIMAG Metagenome-assembled Genome |
| single amplified genome | Use for single amplified genome sequences produced by isolating individual cells, amplifying the genome of each cell using whole genome amplification, and then sequencing the amplified DNA. | MISAG Single Amplified Genome |
| uncultivated virus genome | Use for uncultivated virus genome identified in metagenome and metatranscriptome datasets. | MIUVIG Uncultivated Virus Genome |
| amplicon specimen | Use for any type of marker gene sequences, eg, 16S, 18S, 23S, 28S rRNA or COI obtained from cultured or voucher-identifiable specimens. | MIMARKS Specimen |
| cultured bacteria or archaea | Use for cultured bacterial or archaeal genomic sequences. | MIGS Cultured Bacterial/Archaeal |
| viral genome | Use for virus genomic sequences. | MIGS Viral |
| eukaryotic genome | Use for eukaryotic genomic sequences. | MIGS Eukaryotic |

For most NOAA 'Omics projects, the `water` or `sediment` environmental packages will be appropriate.

## Preparation metadata templates 

Preparation metadata is directly related to the preparation of the biomaterial undergoing the 'omics assay and the process of performing the assay. A primary sample could be split (aliquoted) and processed through multiple preparation methods; therefore, there could be multiple sets of preparation metadata for a single set of samples.  

NCBI repositories (e.g., SRA, GenBank) provide some templates for the minimum required preparation metadata, while in other cases they require interactive user input. We recommend submitting your sample metadata and generating BioSample accession IDs first, although you can do both steps at the same time. **Recommend creating our own example spreadsheet for prep metadata**

**High-throughput sequencing data (SRA)**

Projects using high-throughput sequencing data (e.g., amplicon, metagenomic, RNASeq, RAD-Seq) can use the [NCBI SRA template](https://ftp-trace.ncbi.nlm.nih.gov/sra/metadata_table/SRA_metadata_acc.xlsx).

** Sanger sequencing**

Projects generated without high-throughput sequencing (e.g., single gene Sanger sequencing) can use the [NCBI Genbank template](https://submit.ncbi.nlm.nih.gov/about/bankit/).  

# Other 'omics data types

For NOAA Omics projects that generate biological data other than DNA/RNA sequencing:

* Targeted quantitative surveys (qPCR, ddPCR…)
* Proteomics
* Metabolomics  

# Submitting processed Omics data

If your 'omics data is processed using bioinformatics, the resulting file(s) from those analyses should also be archived. Below are suggested formats and destinations repositories for common environmental 'omics datasets. Please note that, although NOAA's Coral Reef Information System ([CoRIS](https://www.coris.noaa.gov/CoRIS)) is the preferred venue for archiving NOAA-funded coral reef data, all CoRIS submissions are handled by NCEI.

**Table 2.** Suggested formats and destinations repositories for common environmental omics datasets. Please note that, although NOAA's Coral Reef Information System ([CoRIS](https://www.coris.noaa.gov/CoRIS)) is the preferred venue for archiving NOAA-funded coral reef data, all CoRIS submissions are handled by NCEI.

Data type | Data formats (non-exhaustive) | Repository
-- | -- | --
DNA reference sequences | GenBank format | [NCBI GenBank](https://www.ncbi.nlm.nih.gov/genbank/submit/)
DNA sequence data (amplicon, metagenomic, RAD-Seq) | Raw FASTQ | [NCBI SRA](https://www.ncbi.nlm.nih.gov/sra/docs/submit/)
Amplicon Sequence Variants | Reference FASTA | [NCEI](https://www.ncei.noaa.gov/archive)
RNA sequence data (RNA-Seq) | Raw FASTQ | [NCBI SRA](https://www.ncbi.nlm.nih.gov/sra/docs/submit/)
Functional genomics data (quantitative gene expression, ChIP-Seq, HiC-seq, methylation seq) | Metadata, processed data (e.g., raw read counts), SRA accessions| [NCBI GEO](https://www.ncbi.nlm.nih.gov/geo/info/submission.html)
RNA transcript assemblies | FASTA or SQN file | [NCBI TSA](https://www.ncbi.nlm.nih.gov/genbank/tsa/)
Genome assemblies | FASTA or SQN file, optional AGP file to orient scaffolds | [NCBI WGS](https://www.ncbi.nlm.nih.gov/genbank/genomesubmit/)
Quantitative PCR data | Tab-delimited text | [NCEI](https://www.ncei.noaa.gov/archive)
Mass spectrometry data (metabolomics, proteomics) | Raw mass spectra, MZML, MZID | [ProteomeXChange](https://www.proteomexchange.org/), [Metabolomics Workbench](https://www.metabolomicsworkbench.org/)
Coral reef data | Tab-delimited text, HDF, or netCDF (less preferable) | [CoRIS](https://www.coris.noaa.gov/CoRIS) (via [NCEI](https://www.ncei.noaa.gov/archive))
Feature observation tables and feature metadata | BIOM (HDF5) format (feature observation tables), tab-delimited text (feature metadata) | [NCEI](https://www.ncei.noaa.gov/archive) (size permitting), [Zenodo](https://zenodo.org/), or [Figshare](https://figshare.com/)
Reference database | FASTA (sequences) and TSV (taxonomy) | [Zenodo](https://zenodo.org/) or [FigShare](https://figshare.com/) or [Dryad](https://datadryad.org/stash)
Analysis code | Commented code and Jupyter notebooks | GitHub (optionally archived on [Zenodo](https://zenodo.org/) or [FigShare](https://figshare.com/) or [Dryad](https://datadryad.org/stash))
Figure code   | Commented code for recreating figures (R, etc) | GitHub (optionally archived on [Zenodo](https://zenodo.org/) or [FigShare](https://figshare.com/) or [Dryad](https://datadryad.org/stash))
