---
name: long-read-methylation
description: Calls and analyzes DNA methylation (5mC, 5hmC, 6mA) from Oxford Nanopore or PacBio HiFi data - checks for MM/ML modified-base tags, aligns keeping them, builds bedMethyl pileups with modkit or pb-CpG-tools, filters by depth, phases by haplotype with WhatsHap or HiPhase, and finds differentially methylated regions with DSS or modkit dmr. Use when a user says "call methylation from Nanopore", "5mC from HiFi", "modkit pileup", "haplotype-specific methylation", "find DMRs", or shares a modBAM.
---

# Long-read methylation

Use for modified-base analysis from native-DNA long reads. Record every tool version and the basecalling or kinetics model.

## Inputs (ask for anything missing)

- Platform and data: ONT POD5 or a basecalled BAM (with Dorado version and model), or PacBio HiFi BAM (Revio or Sequel II).
- Reference genome (FASTA, version e.g. GRCh38 or T2T-CHM13).
- Modifications of interest (5mCG, 5hmCG, all-context 5mC, 6mA) and the design: samples, groups, replicates.
- Minimum depth per site (default 5x; confirm with the user).

## Step 1: confirm modified-base calls exist (gate)

```sh
samtools view input.bam | head -1000 | grep -c 'MM:Z'      # also check ML:B:C
samtools view -H input.bam | grep '^@PG'                      # basecaller and model
```
- ONT: modified calls need a Dorado modified-base model, e.g. `dorado basecaller sup,5mCG_5hmCG pod5/ > calls.bam` (or `--modified-bases 5mCG_5hmCG`). Run `dorado download --list` to see models for the chemistry.
- PacBio: Revio and recent SMRT Link write 5mCpG MM/ML tags for HiFi by default; older HiFi BAMs with kinetics can be processed with `jasmine` (formerly primrose).
If the BAM has no MM/ML tags, stop and tell the user they must re-basecall (ONT, needs the POD5/FAST5 signal) or re-run CpG calling from kinetics (PacBio); methylation cannot be recovered from FASTQ alone.

## Step 2: align, keeping tags

- ONT: `dorado aligner ref.fa calls.bam | samtools sort -@8 -o aligned.bam` or
  `samtools fastq -T MM,ML calls.bam | minimap2 -ax map-ont -y ref.fa - | samtools sort -@8 -o aligned.bam` (`-y` copies the tags).
- PacBio: `pbmm2 align ref.fa hifi.bam aligned.bam --preset HIFI --sort`.
Then `samtools index aligned.bam`. Check that MM/ML survive in the aligned BAM (repeat Step 1).

## Step 3: optional phasing (haplotype-resolved work)

Call small variants (Clair3 for ONT, DeepVariant for HiFi), then phase and tag:
```sh
whatshap phase -o phased.vcf.gz --reference ref.fa variants.vcf.gz aligned.bam
tabix -p vcf phased.vcf.gz
whatshap haplotag -o haplotagged.bam --reference ref.fa phased.vcf.gz aligned.bam
```
(HiPhase does joint phasing for PacBio HiFi.) Reads get HP tags 1/2.

## Step 4: pileup to bedMethyl

- ONT (or any modBAM): `modkit pileup aligned.bam sample.bed --ref ref.fa --cpg --combine-strands -t 16`. Per haplotype: add `--partition-tag HP`. Check `modkit summary aligned.bam` first for the call threshold and pass fraction.
- PacBio: `aligned_bam_to_cpg_scores --bam aligned.bam --output-prefix sample --threads 16` (pb-CpG-tools; add `--modsites-mode reference`, and per-haplotype output is written when HP tags exist).
Then `bgzip sample.bed && tabix -p bed sample.bed.gz`.

## Step 5: QC and filtering

Report per sample: mapped reads, median coverage at CpGs, number of CpGs at or above the minimum depth, mean CpG methylation, and (5hmC if called) its mean. Drop sites below the minimum depth. Global methylation at CpG in mammalian somatic tissue is typically high (around 70-80%); a value far off suggests a model or reference problem, so flag it.

## Step 6: differential methylation

- With replicates: DSS in R (`DMLtest(BSobj, group1=..., group2=..., smoothing=TRUE)`, then `callDMR(dml, p.threshold=0.01, delta=0.1)`; for multi-factor designs, `DMLfit.multiFactor`). Convert bedMethyl to DSS input columns chr, pos, N (valid coverage), X (modified count).
- `modkit dmr pair -a a.bed.gz -b b.bed.gz -o dmr.bed --ref ref.fa --base C -r regions.bed` for region or single-site comparisons; check `modkit dmr pair --help` in the installed version for replicate support before using it with replicates.
- Without replicates, say that statistical inference is limited and report effect sizes only.
Report DMRs with location, number of CpGs, mean methylation per group, difference (effect size), and q-value (FDR).

## Rules

- Never compare samples basecalled with different modified-base models without saying so; model changes shift calls.
- Never report a DMR count or q-value you did not compute.

## Output

```
Platform / model: <Dorado x.y, model> or <PacBio SMRT Link x, CpG tool>
Reference: <name>   Min depth: <n>x

QC:
| Sample | Mapped reads | Median CpG depth | CpGs >= min depth | Mean 5mCpG % | Mean 5hmCpG % |

DMRs (top, full table in dmr.tsv):
| chr | start | end | nCpG | mean A % | mean B % | diff | q-value | nearest gene |

Files: <sample>.bed.gz (bedMethyl), dmr.tsv
Commands with tool versions: <list>
```
