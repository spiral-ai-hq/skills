---
name: genome-assembly-annotation
description: Plans and runs a de novo genome assembly and annotation from long reads (PacBio HiFi, Oxford Nanopore, optional Hi-C or short reads) with QC gates at each stage - k-mer profiling with GenomeScope, hifiasm / Flye / Verkko assembly, BUSCO, Merqury QV, purge_dups, FCS-GX contamination screening, repeat masking and BRAKER3 or Bakta annotation. Use when a user says "assemble this genome", "HiFi assembly", "Nanopore assembly", "check my assembly quality", "BUSCO score", or "annotate my genome".
---

# Genome assembly and annotation

Use for a de novo eukaryotic or prokaryotic genome from long reads. Run each stage, check its gate, and only then move on. Record every tool version (`<tool> --version`) as you go.

## Inputs (ask for anything missing)

- Read type: PacBio HiFi, ONT (simplex or duplex; basecaller and model, e.g. Dorado sup), ultra-long ONT, Hi-C, Illumina short reads.
- Expected genome size (or none), ploidy, heterozygosity if known, organism group (for BUSCO lineage and annotation tool).
- Compute available (cores, RAM): hifiasm and Verkko on large genomes need hundreds of GB.
- RNA-seq or Iso-Seq data and protein evidence for eukaryotic annotation.

## Stage 1: read QC (gate: enough depth)

```sh
seqkit stats -a -T reads.fq.gz                       # total bases, N50, read lengths
# k-mer profile (k=21) for genome size, heterozygosity, ploidy
jellyfish count -C -m 21 -s 1G -t 16 -o reads.jf <(zcat reads.fq.gz)
jellyfish histo -t 16 reads.jf > reads.histo
genomescope2 -i reads.histo -o genomescope -k 21 -p <ploidy>
```
(KMC can replace jellyfish; use HiFi or short reads for k-mer profiling, not raw ONT simplex.) Depth = total bases / genome size. As rough guides, hifiasm works from about 15-20x HiFi per haplotype and Flye from about 30x ONT; below that, warn the user and stop unless they accept a fragmented assembly.

## Stage 2: assembly (choose by data, say why)

- HiFi only: `hifiasm -o asm -t 32 hifi.fq.gz`. With Hi-C for phased haplotypes: add `--h1 hic_R1.fq.gz --h2 hic_R2.fq.gz`. With ultra-long ONT: add `--ul ul.fq.gz`. Convert GFA to FASTA: `awk '/^S/{print ">"$2; print $3}' asm.bp.p_ctg.gfa > asm.fa`.
- ONT only: `flye --nano-hq ont.fq.gz --out-dir flye --threads 32` (use `--nano-raw` for older basecalls). Polish with Medaka if the basecalling model is supported.
- HiFi plus ONT ultra-long, aiming for telomere-to-telomere: `verkko -d verkko --hifi hifi.fq.gz --nano ont.fq.gz` (add `--hic1/--hic2` for Hi-C phasing).
- Prokaryote: Flye (ONT) or hifiasm/Flye `--pacbio-hifi` (HiFi); check circularization in the Flye `assembly_info.txt`.
- Scaffolding with Hi-C (eukaryotes): YaHS (`yahs asm.fa hic_to_asm.bam`) after mapping Hi-C reads per the Arima or Dovetail pipeline.

## Stage 3: assembly QC (gate: completeness and duplication)

```sh
seqkit stats -a asm.fa                                  # contig count, N50, total length
busco -i asm.fa -m genome -l <lineage>_odb10 -c 16 -o busco_asm   # run `busco --list-datasets` to pick lineage
meryl k=21 count output reads.meryl hifi.fq.gz
merqury.sh reads.meryl asm.fa merqury_out              # QV and k-mer completeness
```
Gates:
- Total length within about 10-15% of the GenomeScope or expected size; much larger often means retained haplotigs.
- BUSCO duplicated > 5% in a haploid or collapsed diploid assembly: likely haplotig retention. Run purge_dups (`minimap2 -x map-hifi`, `pbcstat`, `calcuts`, `purge_dups`, `get_seqs`) and re-run BUSCO.
- Merqury QV: report it; QV 40 = 1 error per 10 kb. Compare primary vs alternate or hap1 vs hap2.

## Stage 4: contamination screen (gate: clean before annotation)

```sh
python3 fcs.py screen genome --fasta asm.fa --out-dir fcs_out --gx-db <gxdb_path> --tax-id <NCBI taxid>
```
FCS-GX needs a large database (hundreds of GB RAM unless memory-mapped from fast disk). Without it, use BlobToolKit (GC, coverage and BLAST/Diamond hits per contig). Remove or trim flagged contigs; FCS-adaptor for adaptor contamination. Required for NCBI submission.

## Stage 5: annotation

Eukaryote:
```sh
BuildDatabase -name asmdb asm.clean.fa
RepeatModeler -database asmdb -threads 16 -LTRStruct
RepeatMasker -pa 16 -lib asmdb-families.fa -xsmall -gff asm.clean.fa    # soft-mask
braker.pl --genome=asm.clean.fa.masked --bam=rnaseq_sorted.bam --prot_seq=orthodb_proteins.fa --threads 16
busco -i braker/braker.aa -m proteins -l <lineage>_odb10 -o busco_prot
```
(BRAKER3 when both RNA-seq and proteins exist; BRAKER2 with proteins only; BRAKER1 with RNA-seq only. Fungi: add `--fungus`.)

Prokaryote: `bakta --db <bakta_db> --output bakta asm.clean.fa --threads 16`, or NCBI PGAP for GenBank submission.

## Rules

- Never report a metric you did not compute; quote tool output.
- State the BUSCO lineage dataset and version (odb10, odb12) with every BUSCO score.

## Output

```
| Stage | Tool (version) | Key metrics | Gate | Pass/Fail |
| Read QC | seqkit, GenomeScope2 | bases, read N50, est. size, het %, depth | depth >= ... | |
| Assembly | hifiasm/Flye/Verkko | contigs, N50, total length | size within 15% | |
| QC | BUSCO (lineage), Merqury | C/S/D/F/M %, QV, k-mer completeness | D < 5% | |
| Contamination | FCS-GX / BlobToolKit | contigs removed, bases removed | clean | |
| Annotation | RepeatMasker, BRAKER3/Bakta | % masked, genes, protein BUSCO | | |
```
Then the exact commands run, and a methods paragraph naming each tool, version and key parameter.
