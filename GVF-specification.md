**UNDER DEVELOPMENT - DRAFT**

The GVF file produced by nf-ncov-voc follows the standard Genome Variation Format 1.10 specification available at https://github.com/The-Sequence-Ontology/Specifications/blob/master/gvf.md. 

In addition, the `Attributes` column (Column 9) contains several key-value pairs that are custom to the nf-ncov-voc workflow. This page describes all the standard and custom keys found in the `Attributes` column of the output GVF, and what their permissible values are.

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
_SEE https://github.com/cidgoh/nf-ncov-voc/issues/205</span>_

- ****Required:**** Optional
- ****Standard or custom:**** Custom
- ****Scope:**** Mutation
- ****Description:**** A sequence datum which describes a mutation, written in the user's own notation.
- ****Valid Values:**** Any string.
- ****Null Values:**** `n/a`
- ****Format:**** A single value.
- ****Examples:**** 
``original_mutation_description=V70del;``
``original_mutation_description=C3563S;``,
``original_mutation_description=12-bp deletion in E at position 54647;``,
``original_mutation_description=D to G substitution at amino acid 614;``
- ****Source file:**** VCF, derived from ``HGVS.c | HGVS.p`` in the `ANN` column computed by SnpEFF. Equivalent to the GVF keys `aa_name` with 'p.' removed, or `nt_name` if `aa_name=n/a`. _(BUG - SHOULD BE FROM FUNCTIONAL ANNOTATION TSV)_
- ****Source script:**** [vcf2gvf.py](https://github.com/cidgoh/nf-ncov-voc/blob/flu-mvp/bin/vcf2gvf.py) _(BUG - SHOULD BE FROM [addfunctions2gvf.py](https://github.com/cidgoh/nf-ncov-voc/blob/flu-mvp/bin/addfunctions2gvf.py))_


## alias

- ****Required:**** Optional
- ****Standard or custom:**** Custom
- ****Scope:**** SARS-CoV-2 ORF1ab mutations
- ****Description:**** Specific to Orf1ab mutations in SARS-CoV-2. Amino acid mutation names are reindexed according to the amino acid position of each nonstructural protein being "1".
- ****Valid Values:**** One-letter amino acid mutation names.
- ****Null Values:**** `n/a`
- ****Format:**** A single value.
- ****Example:**** ``original_mutation_description=T6891T;alias=T93T;``
- ****Source file:**** ``aa_start`` in [NC_045512.2.json](https://github.com/cidgoh/nf-ncov-voc/blob/flu-mvp/assets/virus_geneCoordinates/NC_045512.2/NC_045512.2.json)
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
_SEE https://github.com/cidgoh/nf-ncov-voc/issues/203 AND https://github.com/cidgoh/nf-ncov-voc/issues/196_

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
_SEE https://github.com/cidgoh/nf-ncov-voc/issues/203 AND https://github.com/cidgoh/nf-ncov-voc/issues/196_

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
_SEE https://github.com/cidgoh/nf-ncov-voc/issues/203 AND https://github.com/cidgoh/nf-ncov-voc/issues/196_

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
_SEE https://github.com/cidgoh/nf-ncov-voc/issues/203 AND https://github.com/cidgoh/nf-ncov-voc/issues/196_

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

- ****Required:****
- ****Standard or custom:**** Custom
- ****Scope:**** Protein
- ****Description:****
- ****Valid Values:**** 
- ****Null Values:**** _UNDER DEVELOPMENT - TBA_
- ****Format:**** A string value.
- ****Example:**** ``product=surface glycoprotein;``
- ****Source file:**** ``product`` in `assets/virus_geneCoordinates/*/*.json` for records with ``type==CDS``
- ****Source script:**** [vcf2gvf.py](https://github.com/cidgoh/nf-ncov-voc/blob/flu-mvp/bin/vcf2gvf.py), using `map_pos_to_gene_protein()` in [functions.py](https://github.com/cidgoh/nf-ncov-voc/blob/flu-mvp/bin/functions.py)


## protein_alias

- ****Required:****
- ****Standard or custom:**** Custom
- ****Scope:**** 
- ****Description:****
- ****Valid Values:**** 
- ****Format:**** 
- ****Example:**** ``protein_alias=n/a;``
- ****Source file:****
- ****Source script:****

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

- ****Required:****
- ****Standard or custom:**** Custom
- ****Scope:**** 
- ****Description:****
- ****Valid Values:**** 
- ****Format:**** 
- ****Example:**** ``protein_id=YP_009724390.1;``
``protein_symbol`` in `assets/virus_geneCoordinates/*/*.json` for records with ``type==CDS``
- ****Source script:**** [vcf2gvf.py](https://github.com/cidgoh/nf-ncov-voc/blob/flu-mvp/bin/vcf2gvf.py), using `map_pos_to_gene_protein()` in [functions.py](https://github.com/cidgoh/nf-ncov-voc/blob/flu-mvp/bin/functions.py)


## alias_protein_id

- ****Required:**** Optional
- ****Standard or custom:**** Custom
- ****Scope:**** SARS-CoV-2 ORF1ab mutations
- ****Description:**** The RefSeq accession number for a nonstructural protein in ORF1ab (SARS-CoV-2).
- ****Valid Values:**** Any of the `\protein_id` values for nsps in [ORF1ab](https://www.ncbi.nlm.nih.gov/protein/YP_009724389.1)
- ****Null Values:**** `n/a`
- ****Format:**** A single value.
- ****Example:**** ``alias_protein_id=YP_009725311.1;``
- ****Source file:**** ``alias_protein_id`` for nsp records in [NC_045512.2.json](https://github.com/cidgoh/nf-ncov-voc/blob/flu-mvp/assets/virus_geneCoordinates/NC_045512.2/NC_045512.2.json)
- ****Source script:**** [vcf2gvf.py](https://github.com/cidgoh/nf-ncov-voc/blob/flu-mvp/bin/vcf2gvf.py), using `add_alias_names()` in [functions.py](https://github.com/cidgoh/nf-ncov-voc/blob/flu-mvp/bin/functions.py)

## locus_tag

- ****Required:****
- ****Standard or custom:**** Custom
- ****Scope:**** 
- ****Description:****
- ****Valid Values:**** 
- ****Format:**** 
- ****Example:**** ``locus_tag=GU280_gp02;``
- ****Source file:****
- ****Source script:****

## ps_filter

- ****Required:****
- ****Standard or custom:**** Custom
- ****Scope:**** 
- ****Description:****
- ****Valid Values:**** 
- ****Format:**** 
- ****Example:**** ``ps_filter=n/a;``
- ****Source file:****
- ****Source script:****


## ps_exc

- ****Required:****
- ****Standard or custom:**** Custom
- ****Scope:**** 
- ****Description:****
- ****Valid Values:**** 
- ****Format:**** 
- ****Example:**** ``ps_exc=n/a;``
- ****Source file:****
- ****Source script:****

## mat_pep

- ****Required:****
- ****Standard or custom:**** Custom
- ****Scope:**** 
- ****Description:****
- ****Valid Values:**** 
- ****Format:**** 
- ****Example:**** ``mat_pep=n/a;``
- ****Source file:****
- ****Source script:****

## mat_pep_desc

- ****Required:****
- ****Standard or custom:**** Custom
- ****Scope:**** 
- ****Description:****
- ****Valid Values:**** 
- ****Format:**** 
- ****Example:**** ``mat_pep_desc=n/a;``
- ****Source file:****
- ****Source script:****

## mat_pep_acc

- ****Required:****
- ****Standard or custom:**** Custom
- ****Scope:**** 
- ****Description:****
- ****Valid Values:**** 
- ****Format:**** 
- ****Example:**** ``mat_pep_acc=n/a;``
- ****Source file:****
- ****Source script:****

## ro

- ****Required:****
- ****Standard or custom:**** Custom
- ****Scope:**** 
- ****Description:****
- ****Valid Values:**** 
- ****Format:**** 
- ****Example:**** ``ro=0;``
- ****Source file:****
- ****Source script:****

## ao

- ****Required:****
- ****Standard or custom:**** Custom
- ****Scope:**** 
- ****Description:****
- ****Valid Values:**** 
- ****Format:**** 
- ****Example:**** ``ao=5;``
- ****Source file:****
- ****Source script:****

## dp

- ****Required:****
- ****Standard or custom:**** Custom
- ****Scope:**** 
- ****Description:****
- ****Valid Values:**** 
- ****Format:**** 
- ****Example:**** ``dp=5;``
- ****Source file:****
- ****Source script:****

## sample_size

- ****Required:****
- ****Standard or custom:**** Custom
- ****Scope:**** 
- ****Description:****
- ****Valid Values:**** 
- ****Format:**** 
- ****Example:**** ``sample_size=6;``
- ****Source file:****
- ****Source script:****

## Reference_seq

- ****Required:****
- ****Standard or custom:**** Custom
- ****Scope:**** 
- ****Description:****
- ****Valid Values:**** 
- ****Format:**** 
- ****Example:**** ``Reference_seq=ATACATG;``
- ****Source file:****
- ****Source script:****

## Variant_seq

- ****Required:****
- ****Standard or custom:**** Custom
- ****Scope:**** 
- ****Description:****
- ****Valid Values:**** 
- ****Format:**** 
- ****Example:**** ``Variant_seq=A;``
- ****Source file:****
- ****Source script:****

## nt_name

- ****Required:****
- ****Standard or custom:**** Custom
- ****Scope:**** 
- ****Description:****
- ****Valid Values:**** 
- ****Format:**** 
- ****Example:**** ``nt_name=g.204_209delACATGT;``
- ****Source file:****
- ****Source script:****

## aa_name

- ****Required:****
- ****Standard or custom:**** Custom
- ****Scope:**** 
- ****Description:****
- ****Valid Values:**** 
- ****Format:**** 
- ****Example:**** ``aa_name=p.H69_V70del;``
- ****Source file:****
- ****Source script:****

## hgvs_nt

- ****Required:****
- ****Standard or custom:**** Custom
- ****Scope:**** 
- ****Description:****
- ****Valid Values:**** 
- ****Format:**** 
- ****Example:**** ``hgvs_nt=NC_045512.2(GU280_gp02):g.204_209del;``
- ****Source file:****
- ****Source script:****

## hgvs_aa

- ****Required:****
- ****Standard or custom:**** Custom
- ****Scope:**** 
- ****Description:****
- ****Valid Values:**** 
- ****Format:**** 
- ****Example:**** ``hgvs_aa=YP_009724390.1:p.His69_Val70del;``
- ****Source file:****
- ****Source script:****

## hgvs_alias

- ****Required:****
- ****Standard or custom:**** Custom
- ****Scope:**** 
- ****Description:****
- ****Valid Values:**** 
- ****Format:**** 
- ****Example:**** ``hgvs_alias=n/a;``
- ****Source file:****
- ****Source script:****

## heterozygosity

- ****Required:****
- ****Standard or custom:**** Custom
- ****Scope:**** 
- ****Description:****
- ****Valid Values:**** 
- ****Format:**** 
- ****Example:**** ``heterozygosity=n/a;``
- ****Source file:****
- ****Source script:****

## vcf_gene

- ****Required:****
- ****Standard or custom:**** Custom
- ****Scope:**** 
- ****Description:****
- ****Valid Values:**** 
- ****Format:**** 
- ****Example:**** ``vcf_gene=S;``
- ****Source file:****
- ****Source script:****

## mutation_type

- ****Required:****
- ****Standard or custom:**** Custom
- ****Scope:**** 
- ****Description:****
- ****Valid Values:**** 
- ****Format:**** 
- ****Example:**** ``mutation_type=n/a;``
- ****Source file:****
- ****Source script:****

## viral_lineage

- ****Required:****
- ****Standard or custom:**** Custom
- ****Scope:**** 
- ****Description:****
- ****Valid Values:**** 
- ****Format:**** 
- ****Example:**** ``viral_lineage=XEL.1;``
- ****Source file:****
- ****Source script:****

## clade

- ****Required:****
- ****Standard or custom:**** Custom
- ****Scope:**** 
- ****Description:****
- ****Valid Values:**** 
- ****Format:**** 
- ****Example:**** ``clade=n/a;``
- ****Source file:****
- ****Source script:****

## multi_aa_name

- ****Required:****
- ****Standard or custom:**** Custom
- ****Scope:**** 
- ****Description:****
- ****Valid Values:**** 
- ****Format:**** 
- ****Example:**** ``multi_aa_name=H69_V70del;``
- ****Source file:****
- ****Source script:****

## multiaa_comb_mutation

- ****Required:****
- ****Standard or custom:**** Custom
- ****Scope:**** 
- ****Description:****
- ****Valid Values:**** 
- ****Format:**** 
- ****Example:**** ``multiaa_comb_mutation=H69del;``
- ****Source file:****
- ****Source script:****

## alternate_frequency

- ****Required:****
- ****Standard or custom:**** Custom
- ****Scope:**** 
- ****Description:****
- ****Valid Values:**** 
- ****Format:**** 
- ****Example:**** ``alternate_frequency=1.0;``
- ****Source file:****
- ****Source script:****


## measured_variant_functional_effect

- ****Required:****
- ****Standard or custom:**** Custom
- ****Scope:**** 
- ****Description:****
- ****Valid Values:**** 
- ****Format:**** 
- ****Example:**** ``measured_variant_functional_effect=antibody epitope effects;``
- ****Source file:****
- ****Source script:****

## inferred_variant_functional_effect

- ****Required:****
- ****Standard or custom:**** Custom
- ****Scope:**** 
- ****Description:****
- ****Valid Values:**** 
- ****Format:**** 
- ****Example:**** ``inferred_variant_functional_effect=n/a;``
- ****Source file:****
- ****Source script:****

## viral_life_cycle_functional_effect

- ****Required:****
- ****Standard or custom:**** Custom
- ****Scope:**** 
- ****Description:****
- ****Valid Values:**** 
- ****Format:**** 
- ****Example:**** ``viral_life_cycle_functional_effect=n/a;``
- ****Source file:****
- ****Source script:****

## author

- ****Required:****
- ****Standard or custom:**** Custom
- ****Scope:**** 
- ****Description:****
- ****Valid Values:**** 
- ****Format:**** 
- ****Example:**** ``author=Shen;``
- ****Source file:****
- ****Source script:****

## publication_year

- ****Required:****
- ****Standard or custom:**** Custom
- ****Scope:**** 
- ****Description:****
- ****Valid Values:**** 
- ****Format:**** 
- ****Example:**** ``publication_year=2021;``
- ****Source file:****
- ****Source script:****


## DOI

- ****Required:****
- ****Standard or custom:**** Custom
- ****Scope:**** 
- ****Description:****
- ****Valid Values:**** 
- ****Format:**** 
- ****Example:**** ``DOI=doi:10.1101/2021.01.27.428516;``
- ****Source file:****
- ****Source script:****

## PMID

- ****Required:****
- ****Standard or custom:**** Custom
- ****Scope:**** 
- ****Description:****
- ****Valid Values:**** 
- ****Format:**** 
- ****Example:**** ``PMID=pmid:33532764;``
- ****Source file:****
- ****Source script:****

## URL

- ****Required:****
- ****Standard or custom:**** Custom
- ****Scope:**** 
- ****Description:****
- ****Valid Values:**** 
- ****Format:**** 
- ****Example:**** ``URL=https://doi.org/10.1101/2021.01.27.428516;``
- ****Source file:****
- ****Source script:****

## peer_review_status

- ****Required:****
- ****Standard or custom:**** Custom
- ****Scope:**** 
- ****Description:****
- ****Valid Values:**** 
- ****Format:**** 
- ****Example:**** ``peer_review_status=False;``
- ****Source file:****
- ****Source script:****

## citation

- ****Required:****
- ****Standard or custom:**** Custom
- ****Scope:**** 
- ****Description:****
- ****Valid Values:**** 
- ****Format:**** 
- ****Example:**** ``citation=Shen et al. (2021);``
- ****Source file:****
- ****Source script:****

## comb_mutation

- ****Required:****
- ****Standard or custom:**** Custom
- ****Scope:**** 
- ****Description:****
- ****Valid Values:**** 
- ****Format:**** 
- ****Example:**** ``comb_mutation=n/a;``
- ****Source file:****
- ****Source script:****

## variant_functional_effect_description

- ****Required:****
- ****Standard or custom:**** Custom
- ****Scope:**** 
- ****Description:****
- ****Valid Values:**** 
- ****Format:**** 
- ****Example:**** ``variant_functional_effect_description=Reduction in neutralization by mAbs COVA2-15 (~9x), B38 (~14x), S309 (~190x) by this B.1.1.7 pseudotyped virus model.;``
- ****Source file:****
- ****Source script:****

## mutation_functional_annotation_resource

- ****Required:****
- ****Standard or custom:**** Custom
- ****Scope:**** 
- ****Description:****
- ****Valid Values:**** 
- ****Format:**** 
- ****Example:**** ``mutation_functional_annotation_resource=Pokay;``
- ****Source file:****
- ****Source script:****

## functional_annotation_resource

- ****Required:****
- ****Standard or custom:**** Custom
- ****Scope:**** 
- ****Description:****
- ****Valid Values:**** 
- ****Format:**** 
- ****Example:**** ``functional_annotation_resource=Pokay;``
- ****Source file:****
- ****Source script:****

## curator

- ****Required:****
- ****Standard or custom:**** Custom
- ****Scope:**** 
- ****Description:****
- ****Valid Values:**** 
- ****Format:**** 
- ****Example:**** ``curator=Paul Gordon;``
- ****Source file:****
- ****Source script:****

## clade_defining

- ****Required:****
- ****Standard or custom:**** Custom
- ****Scope:**** 
- ****Description:****
- ****Valid Values:**** 
- ****Format:**** 
- ****Example:**** ``clade_defining=True;``
- ****Source file:****
- ****Source script:****

## variant

- ****Required:****
- ****Standard or custom:**** Custom
- ****Scope:**** 
- ****Description:****
- ****Valid Values:**** 
- ****Format:**** 
- ****Example:**** ``variant=Omicron;``
- ****Source file:****
- ****Source script:****

## variant_type

- ****Required:****
- ****Standard or custom:**** Custom
- ****Scope:**** 
- ****Description:****
- ****Valid Values:**** 
- ****Format:**** 
- ****Example:**** ``variant_type=VOC;``
- ****Source file:****
- ****Source script:****

## voi_designation_date

- ****Required:****
- ****Standard or custom:**** Custom
- ****Scope:**** 
- ****Description:****
- ****Valid Values:**** 
- ****Format:**** 
- ****Example:**** ``voi_designation_date=n/a;``
- ****Source file:****
- ****Source script:****

## voc_designation_date

- ****Required:****
- ****Standard or custom:**** Custom
- ****Scope:**** 
- ****Description:****
- ****Valid Values:**** 
- ****Format:**** 
- ****Example:**** ``voc_designation_date=26-Nov-2021;``
- ****Source file:****
- ****Source script:****

## vum_designation_date

- ****Required:****
- ****Standard or custom:**** Custom
- ****Scope:**** 
- ****Description:****
- ****Valid Values:**** 
- ****Format:**** 
- ****Example:**** ``vum_designation_date=24-Nov-2021;``
- ****Source file:****
- ****Source script:****

## status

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

- ****Required:****
- ****Standard or custom:**** Custom
- ****Scope:**** 
- ****Description:****
- ****Valid Values:**** 
- ****Format:**** 
- ****Example:**** ``organism=Severe acute respiratory syndrome coronavirus 2;``
- ****Source file:****
- ****Source script:****


## reference_accession

- ****Required:****
- ****Standard or custom:**** Custom
- ****Scope:**** 
- ****Description:****
- ****Valid Values:**** 
- ****Format:**** 
- ****Example:**** ``citation=reference_accession=NC_045512.2;``
- ****Source file:****
- ****Source script:****

## reference_database_name

- ****Required:****
- ****Standard or custom:**** Custom
- ****Scope:**** 
- ****Description:****
- ****Valid Values:**** 
- ****Format:**** 
- ****Example:**** ``reference_database_name=RefSeq;``
- ****Source file:****
- ****Source script:****

## CVX_code

- ****Required:****
- ****Standard or custom:**** Custom
- ****Scope:**** 
- ****Description:****
- ****Valid Values:**** 
- ****Format:**** 
- ****Example:**** ``CVX_code=n/a;``
- ****Source file:****
- ****Source script:****

## DrugBank_Accession_Number

- ****Required:****
- ****Standard or custom:**** Custom
- ****Scope:**** 
- ****Description:****
- ****Valid Values:**** 
- ****Format:**** 
- ****Example:**** ``DrugBank_Accession_Number=n/a;``
- ****Source file:****
- ****Source script:****

## Antibody_Registry_ID

- ****Required:****
- ****Standard or custom:**** Custom
- ****Scope:**** 
- ****Description:****
- ****Valid Values:**** 
- ****Format:**** 
- ****Example:**** ``Antibody_Registry_ID=n/a;``
- ****Source file:****
- ****Source script:****
