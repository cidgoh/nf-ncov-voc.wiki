**UNDER DEVELOPMENT - DRAFT**

The GVF file produced by nf-ncov-voc follows the standard Genome Variation Format 1.10 specification available at https://github.com/The-Sequence-Ontology/Specifications/blob/master/gvf.md. 

In addition, the `Attributes` column (Column 9) contains 67 key-value pairs, the majority of which are custom to the nf-ncov-voc workflow. This page describes all the standard and custom keys found in the `Attributes` column of the output GVF, and what their permissible values are.

## ID

- ****Required:**** Required
- ****Standard or custom:**** Standard
- ****Scope:**** Mutation
- ****Description:**** An identifier required by the [GVF standard](https://github.com/The-Sequence-Ontology/Specifications/blob/master/gvf.md). In VIRUS-MVP, GVF rows with the same value for `original_mutation_description` get the same ID.
- ****Valid Values:**** `ID_i`, where i is an integer > 0.
- ****Null Values:**** None.
- ****Format:**** A single value.
- ****Example:**** ``ID=ID_54;``
- ****Source file:**** None--automatically assigned by the workflow.
- ****Source script:**** [vcf2gvf.py](https://github.com/cidgoh/nf-ncov-voc/blob/flu-mvp/bin/vcf2gvf.py)

## original_mutation_description 
_Set to be renamed in a future version: SEE https://github.com/cidgoh/nf-ncov-voc/issues/205</span>_

- ****Required:**** Required
- ****Standard or custom:**** Custom
- ****Scope:**** Mutation
- ****Description:**** A sequence datum which describes a mutation.
- ****Valid Values:**** Nucleotide or amino acid mutation names using one-letter amino acid codes.
- ****Null Values:**** `n/a`
- ****Format:**** A single value.
- ****Examples:**** 
``original_mutation_description=H371H;``
- ****Source file:**** VCF, derived from ``HGVS.c | HGVS.p`` in the `ANN` column computed by SnpEFF. Equivalent to the GVF keys `aa_name` with 'p.' removed, or `nt_name` if `aa_name=n/a`.
- ****Source script:**** [vcf2gvf.py](https://github.com/cidgoh/nf-ncov-voc/blob/flu-mvp/bin/vcf2gvf.py) 

## alias

- ****Required:**** Optional
- ****Standard or custom:**** Custom
- ****Scope:**** SARS-CoV-2 ORF1ab mutations, influenza HA mutations, any other mutations belonging to a mature peptide
- ****Description:**** Amino acid mutation names for mutations within a mature peptide are reindexed according to the start position of each mature peptide being "1".
- ****Valid Values:**** One-letter amino acid mutation names.
- ****Null Values:**** `n/a`
- ****Format:**** A single value.
- ****Examples:**** 
``original_mutation_description=T6891T;alias=T93T;``,
``original_mutation_description=Q563Q;alias=Q217Q;``
- ****Source file:**** ``aa_start`` from the respective ``virus_geneCoordinates`` JSON file for a given virus (eg. [NC_045512.2.json](https://github.com/cidgoh/nf-ncov-voc/blob/flu-mvp/assets/virus_geneCoordinates/NC_045512.2/NC_045512.2.json)); only mutations with ``'mat_pep'!='n/a'`` in the GVF are assigned an ``alias`` value.
- ****Source script:**** [vcf2gvf.py](https://github.com/cidgoh/nf-ncov-voc/blob/flu-mvp/bin/vcf2gvf.py), reindexed using regex functions in `add_alias_names()` in [functions.py](https://github.com/cidgoh/nf-ncov-voc/blob/flu-mvp/bin/functions.py)

## gene

- ****Required:**** Required
- ****Standard or custom:**** Custom
- ****Scope:**** Gene
- ****Description:**** The gene symbol, or the word "intergenic" if the mutation falls outside of a reading frame
- ****Valid Values:**** The gene symbol from Genbank: the values for ``gene`` in a GFF3 file.
- ****Null Values:**** ``intergenic``
- ****Format:**** A single value.
- ****Example:**** ``gene=S;``
- ****Source file:**** ``gene`` in `assets/virus_geneCoordinates/*/*.json` for records with ``type==CDS``
- ****Source script:**** [vcf2gvf.py](https://github.com/cidgoh/nf-ncov-voc/blob/flu-mvp/bin/vcf2gvf.py), using `map_pos_to_gene_protein()` in [functions.py](https://github.com/cidgoh/nf-ncov-voc/blob/flu-mvp/bin/functions.py)

## gene_name

- ****Required:**** Optional 
- ****Standard or custom:**** Custom
- ****Scope:**** Gene
- ****Description:**** The ontologized gene name.
- ****Valid Values:**** "gene name (organism) [URI]"
- ****Null Values:**** `n/a`
- ****Format:**** A string value.
- ****Example:**** ``gene_name=surface glycoprotein gene (SARS-CoV-2) [GENEPIO:0101142];``
- ****Source file:**** ``gene_name`` in `assets/virus_geneCoordinates/*/*.json` for records with ``type==gene``
- ****Source script:**** [vcf2gvf.py](https://github.com/cidgoh/nf-ncov-voc/blob/flu-mvp/bin/vcf2gvf.py), using `map_pos_to_gene_protein()` in [functions.py](https://github.com/cidgoh/nf-ncov-voc/blob/flu-mvp/bin/functions.py)

## gene_symbol

- ****Required:**** Optional 
- ****Standard or custom:**** Custom
- ****Scope:**** Gene
- ****Description:**** The ontologized gene symbol.
- ****Valid Values:**** "gene name (organism) [URI]"
- ****Null Values:**** `n/a`
- ****Format:**** A string value.
- ****Example:**** ``gene_symbol=s gene (SARS-CoV-2) [GENEPIO:0101143];``
- ****Source file:**** ``gene_symbol`` in `assets/virus_geneCoordinates/*/*.json` for records with ``type==gene``
- ****Source script:**** [vcf2gvf.py](https://github.com/cidgoh/nf-ncov-voc/blob/flu-mvp/bin/vcf2gvf.py), using `map_pos_to_gene_protein()` in [functions.py](https://github.com/cidgoh/nf-ncov-voc/blob/flu-mvp/bin/functions.py)


## strand_orientation

- ****Required:**** Optional 
- ****Standard or custom:**** Custom
- ****Scope:**** Gene
- ****Description:**** The ontologized term for strand orientation.
- ****Valid Values:**** `sense strand orientation [GENEPIO:0700002]`, `antisense strand orientation [GENEPIO:0700003]`
- ****Null Values:**** `n/a`
- ****Format:**** A string value.
- ****Example:**** ``strand_orientation=sense strand orientation [GENEPIO:0700002];``
- ****Source file:**** ``strand_orientation`` in `assets/virus_geneCoordinates/*/*.json` for records with ``type==gene``
- ****Source script:**** [vcf2gvf.py](https://github.com/cidgoh/nf-ncov-voc/blob/flu-mvp/bin/vcf2gvf.py), using `map_pos_to_gene_protein()` in [functions.py](https://github.com/cidgoh/nf-ncov-voc/blob/flu-mvp/bin/functions.py)


## gene_orientation

- ****Required:**** Optional 
- ****Standard or custom:**** Custom
- ****Scope:**** Gene
- ****Description:**** The ontologized term for gene orientation.
- ****Valid Values:**** `forward gene orientation [GENEPIO:0700004]`, `reverse gene orientation [GENEPIO:0700005]`
- ****Null Values:**** `n/a`
- ****Format:**** A string value.
- ****Example:**** ``gene_orientation=forward gene orientation [GENEPIO:0700004];``
- ****Source file:**** ``gene_orientation`` in `assets/virus_geneCoordinates/*/*.json` for records with ``type==gene``
- ****Source script:**** [vcf2gvf.py](https://github.com/cidgoh/nf-ncov-voc/blob/flu-mvp/bin/vcf2gvf.py), using `map_pos_to_gene_protein()` in [functions.py](https://github.com/cidgoh/nf-ncov-voc/blob/flu-mvp/bin/functions.py)


## product

- ****Required:**** Optional
- ****Standard or custom:**** Custom
- ****Scope:**** Protein
- ****Description:**** The protein product in which a mutation is situated.
- ****Valid Values:**** The protein product from Genbank: the values for ``product`` in a GFF3 file.
- ****Null Values:**** `n/a`
- ****Format:**** A string value.
- ****Example:**** ``product=surface glycoprotein;``
- ****Source file:**** ``product`` in `assets/virus_geneCoordinates/*/*.json` for records with ``type==CDS``
- ****Source script:**** [vcf2gvf.py](https://github.com/cidgoh/nf-ncov-voc/blob/flu-mvp/bin/vcf2gvf.py), using `map_pos_to_gene_protein()` in [functions.py](https://github.com/cidgoh/nf-ncov-voc/blob/flu-mvp/bin/functions.py)


## protein_alias

- ****Required:**** Optional
- ****Standard or custom:**** Custom
- ****Scope:**** Protein
- ****Description:**** The alternative name or names of the protein a mutation is situated in.
- ****Valid Values:**** Values are hand-curated and taken from the literature.
- ****Null Values:**** `n/a`
- ****Format:**** A string value; multiple values are separated with commas.
- ****Examples:**** 
``product=ORF1ab polyprotein;protein_alias=ORF1a;``,
``product=ORF1ab polyprotein-i;protein_alias=ORF1b,ORF1ab;``
- ****Source file:**** Protein aliases are hand-curated and stored in virus-specific JSON files like `assets/virus_genomeAnnotation/*/*_key.json`. [gff2json.py](https://github.com/cidgoh/nf-ncov-voc/blob/flu-mvp/bin/gff2json.py) takes these aliases and adds them to the key ``protein_alias`` in `assets/virus_geneCoordinates/*/*.json`, where [vcf2gvf.py](https://github.com/cidgoh/nf-ncov-voc/blob/flu-mvp/bin/vcf2gvf.py) draws from. The final GVF only includes `protein_alias` values for JSON records with `type==CDS`. Note: `protein_alias` values for records with `type==mature_protein_region_of_CDS` are found under [`mat_pep`](#mat_pep) in the GVF.
- ****Source script:**** [vcf2gvf.py](https://github.com/cidgoh/nf-ncov-voc/blob/flu-mvp/bin/vcf2gvf.py), using `map_pos_to_gene_protein()` in [functions.py](https://github.com/cidgoh/nf-ncov-voc/blob/flu-mvp/bin/functions.py)


## protein_name

- ****Required:**** Optional
- ****Standard or custom:**** Custom
- ****Scope:**** Protein
- ****Description:**** The ontologized protein name.
- ****Valid Values:**** "protein name (organism) [URI]"
- ****Null Values:**** `n/a`
- ****Format:**** A string value.
- ****Example:**** ``protein_name=surface glycoprotein (SARS-CoV-2) [GENEPIO:0101144];``
- ****Source file:**** ``protein_name`` in `assets/virus_geneCoordinates/*/*.json` for records with ``type==CDS``
- ****Source script:**** [vcf2gvf.py](https://github.com/cidgoh/nf-ncov-voc/blob/flu-mvp/bin/vcf2gvf.py), using `map_pos_to_gene_protein()` in [functions.py](https://github.com/cidgoh/nf-ncov-voc/blob/flu-mvp/bin/functions.py)

## protein_symbol

- ****Required:**** Optional
- ****Standard or custom:**** Custom
- ****Scope:**** Protein
- ****Description:**** The ontologized protein symbol.
- ****Valid Values:**** "protein symbol (organism) [URI]"
- ****Null Values:**** `n/a`
- ****Format:**** A string value.
- ****Example:**** ``protein_symbol=S protein (SARS-CoV-2) [GENEPIO:0101145];``
- ****Source file:**** ``protein_symbol`` in `assets/virus_geneCoordinates/*/*.json` for records with ``type==CDS``
- ****Source script:**** [vcf2gvf.py](https://github.com/cidgoh/nf-ncov-voc/blob/flu-mvp/bin/vcf2gvf.py), using `map_pos_to_gene_protein()` in [functions.py](https://github.com/cidgoh/nf-ncov-voc/blob/flu-mvp/bin/functions.py)

## protein_id

- ****Required:**** Optional
- ****Standard or custom:**** Custom
- ****Scope:**** Protein
- ****Description:**** The RefSeq accession number for the protein a mutation is found in.
- ****Valid Values:**** The protein ID from Genbank: the values for ``protein_id`` in a GFF3 file.
- ****Null Values:**** `n/a`
- ****Format:**** A single value.
- ****Example:**** ``protein_id=YP_009724390.1;``
- ****Source file:**** ``protein_id`` in `assets/virus_geneCoordinates/*/*.json` for records with ``type==CDS``
- ****Source script:**** [vcf2gvf.py](https://github.com/cidgoh/nf-ncov-voc/blob/flu-mvp/bin/vcf2gvf.py), using `map_pos_to_gene_protein()` in [functions.py](https://github.com/cidgoh/nf-ncov-voc/blob/flu-mvp/bin/functions.py)


## alias_protein_id

- ****Required:**** Optional
- ****Standard or custom:**** Custom
- ****Scope:**** Mature peptide regions
- ****Description:**** The RefSeq accession number for a nonstructural protein in ORF1ab (SARS-CoV-2), HA (Influenza A) or a mature peptide in another viral genome.
- ****Valid Values:**** Any of the `\protein_id` values for ``mat_peptide`` regions in a GenBank record, eg. nsps in [ORF1ab](https://www.ncbi.nlm.nih.gov/protein/YP_009724389.1) or the equivalents for another virus.
- ****Null Values:**** `n/a`
- ****Format:**** A single value.
- ****Example:**** ``alias_protein_id=YP_009725311.1;``
- ****Source file:**** ``protein_id`` for every record in `assets/virus_geneCoordinates/*/*.json` that has a top-level key matching `mat_pep` in the GVF. Only mutations with ``'mat_pep'!='n/a'`` in the GVF are assigned an ``alias_protein_id`` value.
- ****Source script:**** [vcf2gvf.py](https://github.com/cidgoh/nf-ncov-voc/blob/flu-mvp/bin/vcf2gvf.py), using `add_alias_names()` in [functions.py](https://github.com/cidgoh/nf-ncov-voc/blob/flu-mvp/bin/functions.py)

## locus_tag

- ****Required:**** Optional
- ****Standard or custom:**** Custom
- ****Scope:**** Gene
- ****Description:**** The `locus_tag` for a gene in a GenBank record.
- ****Valid Values:**** The `locus_tag` for a gene in a GenBank record.
- ****Null Values:**** `n/a`
- ****Format:**** A single value.
- ****Example:**** ``locus_tag=GU280_gp02;``
- ****Source file:**** ``locus_tag`` in `assets/virus_geneCoordinates/*/*.json` for records with ``type==CDS``
- ****Source script:**** [vcf2gvf.py](https://github.com/cidgoh/nf-ncov-voc/blob/flu-mvp/bin/vcf2gvf.py), using `map_pos_to_gene_protein()` in [functions.py](https://github.com/cidgoh/nf-ncov-voc/blob/flu-mvp/bin/functions.py)


## ps_filter

- ****Required:**** Optional
- ****Standard or custom:**** Custom
- ****Scope:**** SARS-CoV-2 problematic sites
- ****Description:**** Masking recommendation (mask or interpret with caution). From EMBL-EBI at [https://github.com/W-L/ProblematicSites_SARS-CoV2/](https://github.com/W-L/ProblematicSites_SARS-CoV2/).
- ****Valid Values:**** `mask`, `caution`
- ****Null Values:**** `n/a`
- ****Format:**** A single value.
- ****Example:**** ``ps_filter=mask;``
- ****Source file:**** `ps_filter` in the INFO column of the VCF
- ****Source script:**** [problematic_sites_tag.py](https://github.com/cidgoh/nf-ncov-voc/blob/master/bin/problematic_sites_tag.py) annotates the INFO column of the VCF with `ps_filter`. [vcf2gvf.py](https://github.com/cidgoh/nf-ncov-voc/blob/flu-mvp/bin/vcf2gvf.py) adds `ps_filter` to the GVF, using `parse_INFO()` in [functions.py](https://github.com/cidgoh/nf-ncov-voc/blob/flu-mvp/bin/functions.py).


## ps_exc

- ****Required:**** Optional
- ****Standard or custom:**** Custom
- ****Scope:**** SARS-CoV-2 problematic sites
- ****Description:**** List of reasons for suggested exclusion. From EMBL-EBI at [https://github.com/W-L/ProblematicSites_SARS-CoV2/](https://github.com/W-L/ProblematicSites_SARS-CoV2/).
- ****Valid Values:**** Any of 13 tags listed at [https://github.com/W-L/ProblematicSites_SARS-CoV2/](https://github.com/W-L/ProblematicSites_SARS-CoV2/).
- ****Null Values:**** `n/a`
- ****Format:**** Comma-separated list of string values.
- ****Example:**** ``ps_exc=highly_ambiguous;``
- ****Source file:**** `ps_exc` in the INFO column of the VCF
- ****Source script:**** [problematic_sites_tag.py](https://github.com/cidgoh/nf-ncov-voc/blob/master/bin/problematic_sites_tag.py) annotates the INFO column of the VCF with `ps_exc`. [vcf2gvf.py](https://github.com/cidgoh/nf-ncov-voc/blob/flu-mvp/bin/vcf2gvf.py) adds `ps_exc` to the GVF, using `parse_INFO()` in [functions.py](https://github.com/cidgoh/nf-ncov-voc/blob/flu-mvp/bin/functions.py).


## mat_pep

- ****Required:**** Optional
- ****Standard or custom:**** Custom
- ****Scope:**** Mature peptide regions
- ****Description:**** Mature Peptide ID
- ****Valid Values:**** Values are hand-curated and taken from the literature.
- ****Null Values:**** `n/a`
- ****Format:**** A string value
- ****Examples:**** ``mat_pep=HA1;``, ``mat_pep=nsp2;``
- ****Source file:**** `mat_pep` in the INFO column of the VCF; originally from [`protein_alias`](#protein_alias) in `assets/virus_geneCoordinates/*/*.json` for records with `type==mature_protein_region_of_CDS`
- ****Source script:**** [mature_peptide_annotation.py](https://github.com/cidgoh/nf-ncov-voc/blob/flu-mvp/bin/mature_peptide_annotation.py) annotates the INFO column of the VCF with `mat_pep`. Then [vcf2gvf.py](https://github.com/cidgoh/nf-ncov-voc/blob/flu-mvp/bin/vcf2gvf.py) adds `mat_pep` to the GVF, using `parse_INFO()` in [functions.py](https://github.com/cidgoh/nf-ncov-voc/blob/flu-mvp/bin/functions.py).

## mat_pep_desc

- ****Required:**** Optional
- ****Standard or custom:**** Custom
- ****Scope:**** Mature peptide regions
- ****Description:**** Mature Peptide Description
- ****Valid Values:**** `Note` in a GenBank record with `type==mature_protein_region_of_CDS`
- ****Null Values:**** `n/a`
- ****Format:**** A freetext string value
- ****Example:**** ``mat_pep_desc=nsp5A_3CLpro and nsp5B_3CLpro%3B main proteinase (Mpro)%3B mediates cleavages downstream of nsp4. 3D structure of the SARSr-CoV homolog has been determined (Yang et al.%2C 2003)%3B produced by both pp1a and pp1ab;``
- ****Source file:**** `mat_pep_desc` in the INFO column of the VCF, which is from `Note` in `assets/virus_geneCoordinates/*/*.json` for records with `type==mature_protein_region_of_CDS`, which is from `Note` in the GFF file.
- ****Source script:**** [mature_peptide_annotation.py](https://github.com/cidgoh/nf-ncov-voc/blob/flu-mvp/bin/mature_peptide_annotation.py) annotates the INFO column of the VCF with `mat_pep_desc`. [vcf2gvf.py](https://github.com/cidgoh/nf-ncov-voc/blob/flu-mvp/bin/vcf2gvf.py) adds `mat_pep_desc` to the GVF, using `parse_INFO()` in [functions.py](https://github.com/cidgoh/nf-ncov-voc/blob/flu-mvp/bin/functions.py).


## mat_pep_acc

- ****Required:**** Optional
- ****Standard or custom:**** Custom
- ****Scope:**** Mature peptide regions
- ****Description:**** Mature Peptide Accession Number
- ****Valid Values:**** `ID` in a GenBank record with `type==mature_protein_region_of_CDS`
- ****Null Values:**** `n/a`
- ****Format:**** A string value.
- ****Example:**** ``mat_pep_acc=id-YP_009724389.1:2764..3263;``
- ****Source file:**** `mat_pep_acc` in the INFO column of the VCF, which is from `ID` in `assets/virus_geneCoordinates/*/*.json` for records with `type==mature_protein_region_of_CDS`, which is from `ID` in the GFF file.
- ****Source script:**** [mature_peptide_annotation.py](https://github.com/cidgoh/nf-ncov-voc/blob/flu-mvp/bin/mature_peptide_annotation.py) annotates the INFO column of the VCF with `mat_pep_acc`. [vcf2gvf.py](https://github.com/cidgoh/nf-ncov-voc/blob/flu-mvp/bin/vcf2gvf.py) adds `mat_pep_acc` to the GVF, using `parse_INFO()` in [functions.py](https://github.com/cidgoh/nf-ncov-voc/blob/flu-mvp/bin/functions.py).


## ro

- ****Required:**** Required
- ****Standard or custom:**** Custom
- ****Scope:**** Mutation
- ****Description:**** Reference allele observation count
- ****Valid Values:**** An integer i where 0 <= i < total number of sequences
- ****Null Values:**** No null values are required: there will be an RO value for every mutation.
- ****Format:**** A single value
- ****Example:**** ``ro=0;``
- ****Source file:**** VCF: 'unknown' column
- ****Source script:**** [vcf2gvf.py](https://github.com/cidgoh/nf-ncov-voc/blob/flu-mvp/bin/vcf2gvf.py), using `parse_INFO()` in [functions.py](https://github.com/cidgoh/nf-ncov-voc/blob/flu-mvp/bin/functions.py).

## ao

- ****Required:**** Required
- ****Standard or custom:**** Custom
- ****Scope:**** Mutation
- ****Description:**** Alternate allele observation count
- ****Valid Values:**** An integer i where 1 <= i <= total number of sequences
- ****Null Values:**** No null values are required: there will be an AO value for every mutation.
- ****Format:**** A single value
- ****Example:**** ``ao=5;``
- ****Source file:**** VCF: 'unknown' column
- ****Source script:**** [vcf2gvf.py](https://github.com/cidgoh/nf-ncov-voc/blob/flu-mvp/bin/vcf2gvf.py), using `parse_INFO()` in [functions.py](https://github.com/cidgoh/nf-ncov-voc/blob/flu-mvp/bin/functions.py).


## dp

- ****Required:**** Required
- ****Standard or custom:**** Custom
- ****Scope:**** Nucleotide position
- ****Description:**** Read depth, aka depth of coverage. The total number of reads that overlap a position.
- ****Valid Values:**** An integer i where 1 <= i <= total number of sequences. 
- ****Null Values:**** No null values are required: there will be a DP value for every mutation.
- ****Format:**** A single value
- ****Example:**** ``dp=5;``
- ****Source file:**** VCF: 'unknown' column
- ****Source script:**** [vcf2gvf.py](https://github.com/cidgoh/nf-ncov-voc/blob/flu-mvp/bin/vcf2gvf.py), using `parse_INFO()` in [functions.py](https://github.com/cidgoh/nf-ncov-voc/blob/flu-mvp/bin/functions.py).


## sample_size - to do

- ****Required:**** Optional
- ****Standard or custom:**** Custom
- ****Scope:**** 
- ****Description:****
- ****Valid Values:**** Integers > 0
- ****Null Values:**** `n/a`
- ****Format:**** A single value
- ****Example:**** ``sample_size=6;``
- ****Source file:**** User-provided TSV file **TO DO: LINK TO EXAMPLE FILE**
- ****Source script:**** Provided with the `--size_stats` argument in [vcf2gvf.py](https://github.com/cidgoh/nf-ncov-voc/blob/flu-mvp/bin/vcf2gvf.py), using `find_sample_size()` in [functions.py](https://github.com/cidgoh/nf-ncov-voc/blob/flu-mvp/bin/functions.py).

## Reference_seq - to do

- ****Required:****
- ****Standard or custom:**** Custom
- ****Scope:**** 
- ****Description:****
- ****Valid Values:**** 
- ****Format:**** 
- ****Example:**** ``Reference_seq=ATACATG;``
- ****Source file:****
- ****Source script:****

## Variant_seq - to do

- ****Required:****
- ****Standard or custom:**** Custom
- ****Scope:**** 
- ****Description:****
- ****Valid Values:**** 
- ****Format:**** 
- ****Example:**** ``Variant_seq=A;``
- ****Source file:****
- ****Source script:****

## nt_name - to do

- ****Required:****
- ****Standard or custom:**** Custom
- ****Scope:**** 
- ****Description:****
- ****Valid Values:**** 
- ****Format:**** 
- ****Example:**** ``nt_name=g.204_209delACATGT;``
- ****Source file:****
- ****Source script:****

## aa_name - to do

- ****Required:****
- ****Standard or custom:**** Custom
- ****Scope:**** 
- ****Description:****
- ****Valid Values:**** 
- ****Format:**** 
- ****Example:**** ``aa_name=p.H69_V70del;``
- ****Source file:****
- ****Source script:****

## hgvs_nt - to do

- ****Required:****
- ****Standard or custom:**** Custom
- ****Scope:**** 
- ****Description:****
- ****Valid Values:**** 
- ****Format:**** 
- ****Example:**** ``hgvs_nt=NC_045512.2(GU280_gp02):g.204_209del;``
- ****Source file:****
- ****Source script:****

## hgvs_aa - to do

- ****Required:****
- ****Standard or custom:**** Custom
- ****Scope:**** 
- ****Description:****
- ****Valid Values:**** 
- ****Format:**** 
- ****Example:**** ``hgvs_aa=YP_009724390.1:p.His69_Val70del;``
- ****Source file:****
- ****Source script:****

## hgvs_alias - to do

- ****Required:****
- ****Standard or custom:**** Custom
- ****Scope:**** 
- ****Description:****
- ****Valid Values:**** 
- ****Format:**** 
- ****Example:**** ``hgvs_alias=n/a;``
- ****Source file:****
- ****Source script:****

## heterozygosity - to do

- ****Required:****
- ****Standard or custom:**** Custom
- ****Scope:**** 
- ****Description:****
- ****Valid Values:**** 
- ****Format:**** 
- ****Example:**** ``heterozygosity=n/a;``
- ****Source file:****
- ****Source script:****

## vcf_gene - to do

- ****Required:****
- ****Standard or custom:**** Custom
- ****Scope:**** 
- ****Description:****
- ****Valid Values:**** 
- ****Format:**** 
- ****Example:**** ``vcf_gene=S;``
- ****Source file:****
- ****Source script:****

## mutation_type - to do

- ****Required:****
- ****Standard or custom:**** Custom
- ****Scope:**** 
- ****Description:****
- ****Valid Values:**** 
- ****Format:**** 
- ****Example:**** ``mutation_type=n/a;``
- ****Source file:****
- ****Source script:****

## viral_lineage - to do

- ****Required:****
- ****Standard or custom:**** Custom
- ****Scope:**** 
- ****Description:****
- ****Valid Values:**** 
- ****Format:**** 
- ****Example:**** ``viral_lineage=XEL.1;``
- ****Source file:****
- ****Source script:****

## clade - to do

- ****Required:****
- ****Standard or custom:**** Custom
- ****Scope:**** 
- ****Description:****
- ****Valid Values:**** 
- ****Format:**** 
- ****Example:**** ``clade=n/a;``
- ****Source file:****
- ****Source script:****

## multi_aa_name - to do

- ****Required:****
- ****Standard or custom:**** Custom
- ****Scope:**** 
- ****Description:****
- ****Valid Values:**** 
- ****Format:**** 
- ****Example:**** ``multi_aa_name=H69_V70del;``
- ****Source file:****
- ****Source script:****

## multiaa_comb_mutation - to do

- ****Required:****
- ****Standard or custom:**** Custom
- ****Scope:**** 
- ****Description:****
- ****Valid Values:**** 
- ****Format:**** 
- ****Example:**** ``multiaa_comb_mutation=H69del;``
- ****Source file:****
- ****Source script:****

## alternate_frequency - to do

- ****Required:****
- ****Standard or custom:**** Custom
- ****Scope:**** 
- ****Description:****
- ****Valid Values:**** 
- ****Format:**** 
- ****Example:**** ``alternate_frequency=1.0;``
- ****Source file:****
- ****Source script:****


## measured_variant_functional_effect - to do

- ****Required:**** Optional
- ****Standard or custom:**** Custom
- ****Scope:**** Amino acid variant functional effects
- ****Description:**** The functional category of the mutation impact that is directly measured in a research study.
- ****Valid Values:**** A string value
- ****Null Values:**** `n/a`
- ****Format:**** A semicolon-separated list
- ****Example:**** ``measured_variant_functional_effect=antibody epitope effects;`` **TO DO: CHANGE EXAMPLE TO ONTOLOGY TERM**
- ****Source file:**** Functional annotation TSV
- ****Source script:**** [addfunctions2gvf.py](https://github.com/cidgoh/nf-ncov-voc/blob/flu-mvp/bin/addfunctions2gvf.py)


## inferred_variant_functional_effect - to do

- ****Required:****
- ****Standard or custom:**** Custom
- ****Scope:**** 
- ****Description:****
- ****Valid Values:**** 
- ****Format:**** 
- ****Example:**** ``inferred_variant_functional_effect=n/a;``
- ****Source file:****
- ****Source script:****

## viral_life_cycle_functional_effect - to do

- ****Required:****
- ****Standard or custom:**** Custom
- ****Scope:**** 
- ****Description:****
- ****Valid Values:**** 
- ****Format:**** 
- ****Example:**** ``viral_life_cycle_functional_effect=n/a;``
- ****Source file:****
- ****Source script:****

## author - to do

- ****Required:****
- ****Standard or custom:**** Custom
- ****Scope:**** 
- ****Description:****
- ****Valid Values:**** 
- ****Format:**** 
- ****Example:**** ``author=Shen;``
- ****Source file:****
- ****Source script:****

## publication_year - to do

- ****Required:****
- ****Standard or custom:**** Custom
- ****Scope:**** 
- ****Description:****
- ****Valid Values:**** 
- ****Format:**** 
- ****Example:**** ``publication_year=2021;``
- ****Source file:****
- ****Source script:****


## DOI - to do

- ****Required:****
- ****Standard or custom:**** Custom
- ****Scope:**** 
- ****Description:****
- ****Valid Values:**** 
- ****Format:**** 
- ****Example:**** ``DOI=doi:10.1101/2021.01.27.428516;``
- ****Source file:****
- ****Source script:****

## PMID - to do

- ****Required:****
- ****Standard or custom:**** Custom
- ****Scope:**** 
- ****Description:****
- ****Valid Values:**** 
- ****Format:**** 
- ****Example:**** ``PMID=pmid:33532764;``
- ****Source file:****
- ****Source script:****

## URL - to do

- ****Required:****
- ****Standard or custom:**** Custom
- ****Scope:**** 
- ****Description:****
- ****Valid Values:**** 
- ****Format:**** 
- ****Example:**** ``URL=https://doi.org/10.1101/2021.01.27.428516;``
- ****Source file:****
- ****Source script:****

## peer_review_status - to do

- ****Required:****
- ****Standard or custom:**** Custom
- ****Scope:**** 
- ****Description:****
- ****Valid Values:**** 
- ****Format:**** 
- ****Example:**** ``peer_review_status=False;``
- ****Source file:****
- ****Source script:****

## citation - to do

- ****Required:****
- ****Standard or custom:**** Custom
- ****Scope:**** 
- ****Description:****
- ****Valid Values:**** 
- ****Format:**** 
- ****Example:**** ``citation=Shen et al. (2021);``
- ****Source file:****
- ****Source script:****

## comb_mutation - to do

- ****Required:****
- ****Standard or custom:**** Custom
- ****Scope:**** 
- ****Description:****
- ****Valid Values:**** 
- ****Format:**** 
- ****Example:**** ``comb_mutation=n/a;``
- ****Source file:****
- ****Source script:****

## variant_functional_effect_description - to do

- ****Required:****
- ****Standard or custom:**** Custom
- ****Scope:**** 
- ****Description:****
- ****Valid Values:**** 
- ****Format:**** 
- ****Example:**** ``variant_functional_effect_description=Reduction in neutralization by mAbs COVA2-15 (~9x), B38 (~14x), S309 (~190x) by this B.1.1.7 pseudotyped virus model.;``
- ****Source file:****
- ****Source script:****

## mutation_functional_annotation_resource - to do

- ****Required:****
- ****Standard or custom:**** Custom
- ****Scope:**** 
- ****Description:****
- ****Valid Values:**** 
- ****Format:**** 
- ****Example:**** ``mutation_functional_annotation_resource=Pokay;``
- ****Source file:****
- ****Source script:****

## functional_annotation_resource - to do

- ****Required:****
- ****Standard or custom:**** Custom
- ****Scope:**** 
- ****Description:****
- ****Valid Values:**** 
- ****Format:**** 
- ****Example:**** ``functional_annotation_resource=Pokay;``
- ****Source file:****
- ****Source script:****

## curator - to do

- ****Required:****
- ****Standard or custom:**** Custom
- ****Scope:**** 
- ****Description:****
- ****Valid Values:**** 
- ****Format:**** 
- ****Example:**** ``curator=Paul Gordon;``
- ****Source file:****
- ****Source script:****

## clade_defining - to do

- ****Required:****
- ****Standard or custom:**** Custom
- ****Scope:**** 
- ****Description:****
- ****Valid Values:**** 
- ****Format:**** 
- ****Example:**** ``clade_defining=True;``
- ****Source file:****
- ****Source script:****

## variant - to do

- ****Required:****
- ****Standard or custom:**** Custom
- ****Scope:**** 
- ****Description:****
- ****Valid Values:**** 
- ****Format:**** 
- ****Example:**** ``variant=Omicron;``
- ****Source file:****
- ****Source script:****

## variant_type - to do

- ****Required:****
- ****Standard or custom:**** Custom
- ****Scope:**** 
- ****Description:****
- ****Valid Values:**** 
- ****Format:**** 
- ****Example:**** ``variant_type=VOC;``
- ****Source file:****
- ****Source script:****

## voi_designation_date - to do

- ****Required:****
- ****Standard or custom:**** Custom
- ****Scope:**** 
- ****Description:****
- ****Valid Values:**** 
- ****Format:**** 
- ****Example:**** ``voi_designation_date=n/a;``
- ****Source file:****
- ****Source script:****

## voc_designation_date - to do

- ****Required:****
- ****Standard or custom:**** Custom
- ****Scope:**** 
- ****Description:****
- ****Valid Values:**** 
- ****Format:**** 
- ****Example:**** ``voc_designation_date=26-Nov-2021;``
- ****Source file:****
- ****Source script:****

## vum_designation_date - to do

- ****Required:****
- ****Standard or custom:**** Custom
- ****Scope:**** 
- ****Description:****
- ****Valid Values:**** 
- ****Format:**** 
- ****Example:**** ``vum_designation_date=24-Nov-2021;``
- ****Source file:****
- ****Source script:****

## status - to do

- ****Required:****
- ****Standard or custom:**** Custom
- ****Scope:**** 
- ****Description:****
- ****Valid Values:**** 
- ****Format:**** 
- ****Example:**** ``status=actively_circulating;``
- ****Source file:****
- ****Source script:****

## organism

- ****Required:**** Optional
- ****Standard or custom:**** Custom
- ****Scope:**** Virus species
- ****Description:**** The virus being analyzed.
- ****Valid Values:**** A string value
- ****Null Values:**** `n/a`
- ****Format:**** A single value
- ****Example:**** ``organism=Severe acute respiratory syndrome coronavirus 2;``
- ****Source file:**** Functional annotation TSV
- ****Source script:**** [addfunctions2gvf.py](https://github.com/cidgoh/nf-ncov-voc/blob/flu-mvp/bin/addfunctions2gvf.py)


## reference_accession

- ****Required:**** Optional
- ****Standard or custom:**** Custom
- ****Scope:**** Virus species
- ****Description:**** An identifier that specifies an individual sequence record in a public sequence repository.
- ****Valid Values:**** A string value
- ****Null Values:**** `n/a`
- ****Format:**** A single value
- ****Example:**** ``reference_accession=NC_045512.2;``
- ****Source file:**** Functional annotation TSV
- ****Source script:**** [addfunctions2gvf.py](https://github.com/cidgoh/nf-ncov-voc/blob/flu-mvp/bin/addfunctions2gvf.py)


## reference_database_name

- ****Required:**** Optional
- ****Standard or custom:**** Custom
- ****Scope:**** Virus species
- ****Description:**** An identifier of a biological or bioinformatics database.
- ****Valid Values:**** A string value
- ****Null Values:**** `n/a`
- ****Format:**** A single value
- ****Example:**** ``reference_database_name=RefSeq;``
- ****Source file:**** Functional annotation TSV
- ****Source script:**** [addfunctions2gvf.py](https://github.com/cidgoh/nf-ncov-voc/blob/flu-mvp/bin/addfunctions2gvf.py)

## CVX_code

- ****Required:**** Optional
- ****Standard or custom:**** Custom
- ****Scope:**** Amino acid variant functional effects
- ****Description:**** For vaccine-related functional effects: the CVX code for the vaccine, found at https://www2a.cdc.gov/vaccines/iis/iisstandards/vaccines.asp?rpt=cvx
- ****Valid Values:**** A string value
- ****Null Values:**** `n/a`
- ****Format:**** A single value
- ****Example:**** ``CVX_code=cvx:519;``
- ****Source file:**** Functional annotation TSV
- ****Source script:**** [addfunctions2gvf.py](https://github.com/cidgoh/nf-ncov-voc/blob/flu-mvp/bin/addfunctions2gvf.py)

## DrugBank_Accession_Number

- ****Required:**** Optional
- ****Standard or custom:**** Custom
- ****Scope:**** Amino acid variant functional effects
- ****Description:**** For drug-related functional effects: the DrugBank Accession Number, found at https://go.drugbank.com/
- ****Valid Values:**** A string value
- ****Null Values:**** `n/a`
- ****Format:**** A single value
- ****Example:**** ``DrugBank_Accession_Number=drugbank:DB14761;``
- ****Source file:**** Functional annotation TSV
- ****Source script:**** [addfunctions2gvf.py](https://github.com/cidgoh/nf-ncov-voc/blob/flu-mvp/bin/addfunctions2gvf.py)


## Antibody_Registry_ID

- ****Required:**** Optional
- ****Standard or custom:**** Custom
- ****Scope:**** Amino acid variant functional effects
- ****Description:**** For antibody-related functional effects: the Antibody Registry ID, found at https://www.antibodyregistry.org/
- ****Valid Values:**** A string value
- ****Null Values:**** `n/a`
- ****Format:**** A single value
- ****Example:**** ``Antibody_Registry_ID=AB_3701232;``
- ****Source file:**** Functional annotation TSV
- ****Source script:**** [addfunctions2gvf.py](https://github.com/cidgoh/nf-ncov-voc/blob/flu-mvp/bin/addfunctions2gvf.py)
