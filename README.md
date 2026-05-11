# Bcipep: A Database of B-Cell Epitopes

Welcome to the official repository for Bcipep, a comprehensive and manually curated database of experimentally determined linear B-cell epitopes of varying immunogenicity. This resource is designed to support researchers in peptide-based vaccine design, disease diagnosis, allergy research, and computational immunology.

Web Server: https://webs.iiitd.edu.in/raghava/bcipep/
Mirror Site: http://bioinformatics.uams.edu/mirror/bcipep/
SRS Version: http://srs.ebi.ac.uk/srs6bin/cgbin/wgetz?-page+LibInfo+-lib+BCIPEP

## Citation

Saha, S., Bhasin, M., & Raghava, G. P. S. (2005).
Bcipep: A database of B-cell epitopes.
*BMC Genomics*, 6, 79.
https://doi.org/10.1186/1471-2164-6-79


## About the Database

Bcipep is a comprehensive database of experimentally validated linear (continuous) B-cell epitopes collected from published literature and publicly available databases. It consolidates scattered immunological data into a centralized, searchable platform, enabling systematic exploration of epitope sequences, immunogenicity, pathogen coverage, antibody information, and neutralization potential.

The database integrates information from:

* Literature (PubMed, ScienceDirect)
* Public repositories (SWISS-PROT, PDB, GenBank, MHCBN)
* HIV Molecular Immunology compendium


## Key Features

### Massive Dataset

* 3,031 total entries
* 763 immunodominant epitopes
* 1,797 immunogenic epitopes
* 471 null-immunogenic epitopes

### Extensive Pathogen Coverage

* Virus: 2,046 entries
* Bacteria: 539 entries
* Protozoa: 236 entries
* Fungi: 53 entries
* Others: 157 entries

### Rich Annotations

Each entry includes:

* Amino acid sequence of the epitope
* Source protein name and origin
* Experimental method used for immunogenicity assessment
* Immunogenicity classification (immunodominant / immunogenic / null-immunogenic)
* Pathogen group
* Model organism used for immunization
* Antibody information (monoclonal/polyclonal, isotype, antibody name/number)
* Neutralization potential
* Cross-references to SWISS-PROT, PDB, PubMed, GenBank, and MHCBN

### Neutralization Data

* ~1,309 entries with neutralization information
* 748 entries with confirmed neutralizing anti-peptide antibodies
* 242 antibody structures hyperlinked to PDB via OCA browser

### Structural Data

* Antigenic structure field with PDB codes for proteins containing matching peptides
* Hyperlinks to OCA browser for detailed 3D structural information


## Overview

Bcipep provides experimentally validated data along with:

* Immunogenicity profiles (immunodominant, immunogenic, null-immunogenic)
* Pathogen group and model organism specificity
* Antibody type and neutralization information
* Integrated tools for data retrieval and analysis
* Cross-references to major biological databases


## Web Tools

### Keyword Search
Allows full-text search across all database fields (Peptide Sequence, Source Protein, Publication Reference, Database Reference). Users can restrict search to specific fields and select which fields to display in the output.

### Peptide Search
Enables direct peptide sequence query in Bcipep. Results can be filtered by pathogen group and immunogenicity level (immunodominant, immunogenic, null-immunogenic).

### Mapping of T-Cell Epitopes
Integrates with the MHCBN database to identify overlapping T-cell epitopes and MHC binders within B-cell epitopes retrieved from keyword or peptide search. Helps identify epitopes that can simultaneously activate both B-cell and T-cell arms of immunity.

### Peptide Mapping
Maps known Bcipep epitopes onto a user-submitted query protein sequence. Supports filtering by pathogen group and immunogenicity level. Graphical output allows rapid visual identification of immunogenic regions on target antigens.

### BLAST Search (Antigenic BLAST)
Searches query protein sequences against 1,070 antigenic proteins from SWISS-PROT maintained in Bcipep. Uses the GWBLAST server, which supports multiple alignments and phylogenetic analysis of BLAST output.

### Online Data Submission
Allows researchers to submit newly determined B-cell epitope data directly to Bcipep via the web. Submitted data is cross-checked by the Bcipep team before inclusion.


## Database Construction

The database was built using **PostgreSQL** as the relational database management system (RDBMS). Web interface scripts were written in **PERL, CGI-Perl, and Pgperl**. Data was collected from PubMed, ScienceDirect, and the HIV Molecular Immunology compendium.


## Applications

* Peptide-based vaccine design and candidate epitope identification
* Disease diagnosis using immunodominant linear epitopes
* Allergy research and IgE-type cross-reactivity analysis
* Development and benchmarking of B-cell epitope prediction methods
* Identification of overlapping B-cell and T-cell epitopes for multi-epitope vaccine design
* Screening of transgenic proteins for linear IgE-binding epitopes


## Limitations

* Current version covers only continuous (linear) B-cell epitopes; discontinuous/conformational epitopes are not included
* Limited unique peptides (1,590 unique sequences across 3,031 entries)
* Contains only natural amino acids; modified or synthetic non-natural peptides are excluded
* Adjuvant type and route of immunization are not recorded in the database
* Linear B-cell epitopes do not always generate neutralizing or protective antibodies — conformational dependency must be considered independently


## Contact & Authors

Prof. Gajendra P. S. Raghava
Email: raghava@iiitd.ac.in
raghava@imtech.res.in
https://webs.iiitd.edu.in/raghava


## License

This article is distributed under the
Creative Commons Attribution License (CC BY 2.0)
© 2005 Saha et al; licensee BioMed Central Ltd.

 
