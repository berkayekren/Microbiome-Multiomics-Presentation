# Tools & resources

Links for the tools and databases in *Microbiome Analysis & Multi-omic Integration*, grouped by section of the talk. Where a tool has a documentation site that is friendlier than its source code, both are listed: start with the docs.

Links checked December 2026.

---

## Part I: The microbiome

### Where to obtain data

| Resource | What it is | Link |
|---|---|---|
| NCBI SRA | Raw reads from published studies | https://www.ncbi.nlm.nih.gov/sra |
| ENA | European Nucleotide Archive (EMBL-EBI) | https://www.ebi.ac.uk/ena |
| DDBJ DRA | DNA Data Bank of Japan read archive | https://ddbj.nig.ac.jp/dra |
| MGnify | EMBL-EBI's analysed metagenomes and genomes | https://www.ebi.ac.uk/metagenomics |
| Qiita | Amplicon and shotgun studies with metadata | https://qiita.ucsd.edu |
| curatedMetagenomicData | Ready-to-use shotgun profiles in R | https://github.com/waldronlab/curatedMetagenomicData |
| HMP DACC | Human Microbiome Project data | https://www.hmpdacc.org |
| GMrepo | Curated human gut data with phenotypes | https://gmrepo.humangut.info |

### Bioinformatics: 16S amplicon

| Tool | Step | Docs | Code |
|---|---|---|---|
| QIIME 2 (amplicon) | Whole workflow | https://amplicon-docs.qiime2.org | https://github.com/qiime2/qiime2 |
| QIIME 2 View | Open `.qza` / `.qzv` files in the browser | https://view.qiime2.org | |
| mothur | Whole workflow | | https://github.com/mothur/mothur |
| FastQC | Read quality reports | | https://github.com/s-andrews/FastQC |
| MultiQC | Combine QC reports across samples | | https://github.com/MultiQC/MultiQC |
| cutadapt | Primer and adapter removal | | https://github.com/marcelm/cutadapt |
| DADA2 | Denoising into ASVs | | https://github.com/benjjneb/dada2 |
| Deblur | Denoising into ASVs | | https://github.com/biocore/deblur |
| NanoPlot | Nanopore read QC | | https://github.com/wdecoster/NanoPlot |
| Chopper | Nanopore read filtering | | https://github.com/wdecoster/chopper |
| Filtlong | Long-read filtering | | https://github.com/rrwick/Filtlong |
| Emu | Nanopore full-length 16S profiling | | https://github.com/treangenlab/emu |
| PICRUSt2 | Predicted function from 16S | | https://github.com/picrust/picrust2 |
| ggpicrust2 | Statistics and plots for PICRUSt2 output | https://cran.r-project.org/package=ggpicrust2 | https://github.com/cafferychen777/ggpicrust2 |

### Bioinformatics: shotgun metagenomics (mNGS)

| Tool | Step | Docs | Code |
|---|---|---|---|
| fastp | QC and adapter trimming | | https://github.com/OpenGene/fastp |
| Bowtie 2 | Host read removal (mapping) | | https://github.com/BenLangmead/bowtie2 |
| KneadData | QC + host removal in one step | | https://github.com/biobakery/kneaddata |
| Kraken 2 | Taxonomic classification | | https://github.com/DerrickWood/kraken2 |
| Bracken | Abundance re-estimation for Kraken 2 | | https://github.com/jenniferlu717/Bracken |
| kraken-biom | Combine Kraken/Bracken reports into a BIOM table | | https://github.com/smdabdoub/kraken-biom |
| MetaPhlAn 4 | Marker-based taxonomic profiling | | https://github.com/biobakery/MetaPhlAn |
| HUMAnN | Functional profiling | | https://github.com/biobakery/humann |
| MEGAHIT | Assembly | | https://github.com/voutcn/megahit |
| SPAdes (metaSPAdes) | Assembly | | https://github.com/ablab/spades |
| Flye (metaFlye) | Long-read assembly | | https://github.com/mikolmogorov/Flye |
| MetaBAT 2 | Binning into MAGs | | https://bitbucket.org/berkeleylab/metabat |
| CheckM2 | MAG quality | | https://github.com/chklovski/CheckM2 |
| GTDB-Tk | MAG taxonomy | | https://github.com/Ecogenomics/GTDBTk |
| MOSHPIT | Shotgun workflows inside QIIME 2 | https://moshpit.qiime2.org | https://github.com/bokulich-lab/moshpit |
| bioBakery | Huttenhower lab tool suite | | https://github.com/biobakery |
| nf-core/mag | Nextflow assembly and binning pipeline | | https://github.com/nf-core/mag |

### Reference databases

| Database | Used for | Link |
|---|---|---|
| SILVA | rRNA reference (16S taxonomy) | https://www.arb-silva.de |
| Greengenes2 | 16S taxonomy (QIIME 2 plugin) | https://github.com/biocore/q2-greengenes2 |
| GTDB | Genome-based taxonomy | https://gtdb.ecogenomic.org |

### Statistical pre-processing

| Tool | Step | Code |
|---|---|---|
| decontam | Contaminant identification from blanks | https://github.com/benjjneb/decontam |
| SCRuB | Contamination removal incl. well-to-well leakage | https://github.com/Shenhav-and-Korem-labs/SCRuB |
| ComBat-seq | Batch correction for counts (now part of Bioconductor `sva`) | https://github.com/zhangyuqing/ComBat-seq |
| MMUPHin | Batch correction and meta-analysis | https://github.com/biobakery/MMUPHin |
| ConQuR | Batch correction for microbiome counts | https://github.com/wdl2459/ConQuR |

### Statistics & diversity

| Tool | Used for | Docs | Code |
|---|---|---|---|
| MaAsLin 3 | Abundance + prevalence associations | https://huttenhower.sph.harvard.edu/maaslin | https://github.com/biobakery/maaslin3 |
| ANCOM-BC2 (`ANCOMBC`) | Differential abundance | | https://github.com/FrederickHuangLin/ANCOMBC |
| ALDEx2 | Differential abundance (CLR-based) | | https://github.com/ggloor/ALDEx_bioc |
| LinDA (`MicrobiomeStat`) | Differential abundance | | https://github.com/cafferychen777/MicrobiomeStat |
| SpiecEasi | Compositional co-occurrence networks (also includes SparCC) | | https://github.com/zdk123/SpiecEasi |
| FastSpar | Fast SparCC implementation | | https://github.com/scwatts/fastspar |
| phyloseq | Microbiome data handling and plots in R | | https://github.com/joey711/phyloseq |
| vegan | Diversity, ordination, PERMANOVA | | https://github.com/vegandevs/vegan |

### Downstream databases

| Database | Used for | 16S? | Link |
|---|---|---|---|
| KEGG | Pathways and orthologs | Predicted only | https://www.genome.jp/kegg |
| MetaCyc | Metabolic pathways | Predicted only | https://metacyc.org |
| eggNOG 6 | Orthology and functional annotation | No | http://eggnog6.embl.de |
| CAZy | Carbohydrate-active enzymes | No | https://www.cazy.org |
| dbCAN | CAZyme annotation (web server) | No | https://pro.unl.edu/dbCAN2 |
| run_dbcan | CAZyme annotation (standalone) | No | https://dbcan.readthedocs.io |
| CARD | Antimicrobial resistance genes | No (depth-dependent) | https://card.mcmaster.ca |
| ResFinder | Acquired resistance genes | No (depth-dependent) | https://genepi.food.dtu.dk/resfinder |
| VFDB | Virulence factors | No (depth-dependent) | https://www.mgc.ac.cn/VFs/main.htm |
| GMrepo | Disease associations | Yes | https://gmrepo.humangut.info |
| Disbiome | Disease associations | Yes | https://disbiome.ugent.be |
| BugSigDB | Published microbial signatures | Yes | https://bugsigdb.org |
| MGnify Genomes (incl. UHGG) | Genome catalogues | Limited | https://www.ebi.ac.uk/metagenomics |

---

## Part II: Multi-omic integration

| Tool | Approach | Docs | Code |
|---|---|---|---|
| HAllA | Block-wise all-against-all associations | | https://github.com/biobakery/halla |
| vegan | Procrustes and Mantel tests | | https://github.com/vegandevs/vegan |
| mixOmics | sPLS, DIABLO | https://bioconductor.org/packages/release/bioc/vignettes/mixOmics/inst/doc/vignette.html | https://github.com/mixOmicsTeam/mixOmics |
| MOFA2 (R) | Unsupervised multi-omic factor analysis | https://biofam.github.io/MOFA2 | https://github.com/bioFAM/MOFA2 |
| mofapy2 | MOFA+ model in Python (GPU option) | | https://github.com/bioFAM/mofapy2 |
| MMvec | Microbe–metabolite co-occurrence | | https://github.com/biocore/mmvec |
| MelonnPan | Predicting metabolites from metagenomes | | https://github.com/biobakery/melonnpan |
| mia | Microbiome analysis in Bioconductor, incl. cross-layer associations | | https://github.com/microbiome/mia |
| MultiAssayExperiment | Keep omics layers aligned to one sample table (R) | | https://github.com/waldronlab/MultiAssayExperiment |
| muon / MuData | Multi-omics data container (Python) | | https://github.com/scverse/muon |
