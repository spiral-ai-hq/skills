---
name: metagenome-binning
description: Goes from shotgun metagenomic reads to quality-checked metagenome-assembled genomes (MAGs) with taxonomy - read QC and host removal, MEGAHIT / metaSPAdes / metaFlye / hifiasm-meta assembly, per-sample coverage, binning with MetaBAT2, SemiBin2 and MaxBin2, DAS Tool refinement, CheckM2 quality with MIMAG labels, dRep dereplication, GTDB-Tk taxonomy and per-sample abundance with CoverM. Use when a user says "bin my metagenome", "get MAGs", "metagenome assembled genomes", "CheckM2", "GTDB-Tk classify", or "MIMAG quality".
---

# Metagenome binning to MAGs

Use for shotgun metagenomes (short or long reads). Record each tool's version and each database's release.

## Inputs (ask for anything missing)

- Read type (Illumina paired-end, ONT, PacBio HiFi), number of samples, and the environment (human gut, soil, marine...).
- Host organism, if any, and its reference genome for host removal (e.g. GRCh38 or T2T-CHM13 for human).
- Assembly strategy: per-sample or co-assembly (co-assembly helps low-abundance genomes but mixes strains).
- Compute (RAM for metaSPAdes and GTDB-Tk is large; GTDB-Tk needs its reference data downloaded).

## Steps

1. **QC and host removal**
   ```sh
   fastp -i R1.fq.gz -I R2.fq.gz -o qc_R1.fq.gz -O qc_R2.fq.gz -j s.fastp.json -w 8
   bowtie2 -x host_index -1 qc_R1.fq.gz -2 qc_R2.fq.gz -p 16 | samtools fastq -f 12 -F 256 -1 clean_R1.fq.gz -2 clean_R2.fq.gz -
   ```
   (`-f 12` keeps pairs where both mates are unmapped. For long reads: `minimap2 -ax map-ont host.fa reads.fq | samtools fastq -f 4`.) Report reads before/after and % host. Human reads are personal data: delete the host-mapped reads unless the user's protocol says otherwise.
2. **Assembly**
   - Short reads: `megahit -1 clean_R1.fq.gz -2 clean_R2.fq.gz -o megahit_s1 -t 16` or `metaspades.py -1 ... -2 ... -o spades_s1 -t 16`.
   - ONT: `flye --meta --nano-hq reads.fq.gz --out-dir metaflye -t 16`. HiFi: `hifiasm_meta -o hm -t 32 hifi.fq.gz` (or `metaMDBG`).
   Stats: `seqkit stats -a contigs.fa` (contigs >= 1,500 bp, N50, total length).
3. **Coverage per sample** (map every sample to each assembly for differential coverage):
   ```sh
   bowtie2-build contigs.fa contigs && bowtie2 -x contigs -1 sX_R1 -2 sX_R2 -p 16 | samtools sort -o sX.bam && samtools index sX.bam
   jgi_summarize_bam_contig_depths --outputDepth depth.txt s*.bam
   ```
4. **Binning with at least two binners**
   ```sh
   metabat2 -i contigs.fa -a depth.txt -o bins_metabat/bin -m 1500 -t 16
   SemiBin2 single_easy_bin -i contigs.fa -b s*.bam -o semibin --environment <env, e.g. human_gut> -t 16
   run_MaxBin.pl -contig contigs.fa -abund <per-sample abundance file> -out maxbin/bin -thread 16
   ```
   (SemiBin2 `multi_easy_bin` for multi-sample binning; `--sequencing-type long_read` for long reads.)
5. **Refine with DAS Tool**
   ```sh
   Fasta_to_Contig2Bin.sh -i bins_metabat -e fa > metabat.tsv      # likewise for each binner
   DAS_Tool -i metabat.tsv,semibin.tsv,maxbin.tsv -l metabat,semibin,maxbin -c contigs.fa -o dastool --write_bins -t 16
   ```
6. **Quality with CheckM2**
   ```sh
   checkm2 predict --input dastool/dastool_DASTool_bins -x fa --output-directory checkm2 --threads 16
   barrnap --kingdom bac bin.fa > bin.rrna.gff        # 5S, 16S, 23S
   tRNAscan-SE -B -o bin.trna.txt bin.fa               # -A for archaea
   ```
   Label by MIMAG (Bowers et al. 2017, Nature Biotechnology):
   - High-quality draft: > 90% completeness, < 5% contamination, and 23S, 16S and 5S rRNA present and at least 18 tRNAs.
   - Medium-quality: >= 50% completeness, < 10% contamination.
   - Low-quality: < 50% completeness, < 10% contamination.
   Bins over 10% contamination are not reported as MAGs. A bin with > 90% / < 5% but missing rRNAs or tRNAs is medium quality under MIMAG; say "near-complete" only with that caveat.
7. **Dereplicate across samples**
   ```sh
   dRep dereplicate drep -g mags/*.fa -pa 0.9 -sa 0.95 -comp 50 -con 10 --genomeInfo genomeinfo.csv -p 16
   ```
   (`genomeinfo.csv` columns: genome,completeness,contamination from CheckM2; 95% ANI approximates species level.)
8. **Taxonomy**
   ```sh
   gtdbtk classify_wf --genome_dir drep/dereplicated_genomes -x fa --out_dir gtdbtk --cpus 16 --skip_ani_screen
   ```
   State the GTDB-Tk version and the GTDB release of the reference data (e.g. R220); names change between releases.
9. **Abundance per sample**
   ```sh
   coverm genome -1 sX_R1 -2 sX_R2 --genome-fasta-directory drep/dereplicated_genomes -x fa -m relative_abundance -t 16
   ```

## Output

```
| MAG | Completeness % | Contamination % | MIMAG tier | 16S/23S/5S | tRNAs | Size Mb | N50 | GTDB taxonomy (release) | Abundance s1 | s2 | ... |
```
Plus: read QC table (raw, after QC, after host removal), assembly stats per sample, bin counts per binner and after DAS Tool, and commands with versions.
