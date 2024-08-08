## Quality Control Wdl

### Description:

Description Text

### Inputs:

- Assembly (filepath)
  - Local copy of assembly
- Sample Name (string)
- Read 1 (filepath)
- Read 2 (filepath)

### Input JSON Template:

```
{

    "assembly_qc.assembly": "/path/to/assembly.fastq.gz",

    "assembly_qc.read1": "/path/to/read1.fastq.gz",

    "assembly_qc.read2": "/path/to/read2.fastq.gz",

    "assembly_qc.sample_name": "SampleName"

}
```

### Output:

<div style="display: inline-block; width: 100%;">
    <ul style="width: 50%; float: left;">
        <li>Quast Report (File)</li>
        <li>Largest Contig Value (Int)</li>
        <li>Total Length Value (Int)</li>
        <li>N50 Value (Int)</li>
        <li>N90 Value (Int)</li>
        <li>L50 Value (Int)</li>
        <li>L90 Value (Int)</li>
        <li>Mash Ani (String)</li>
        <li>Mash Genus (String)</li>
        <li>Mash Species (String)</li>
        <li>Mash Subspecies (String)</li>
        <li>Mash Taxaid (String)</li>
        <li>Checkm Output (File)</li>
        <li>Checkm Markerlineage (String)</li>
        <li>Checkm Completeness (String)</li>
        <li>Checkm Contamination (String)</li>
        <li>Checkm Heterogeneity (String)</li>
        <li>Merqury Qv (String)</li>
        <li>Merqury Comp (String)</li>
        <li>Merqury Qv File (File)</li>
    </ul>
    <ul>
        <li>Merqury Completeness File (File)</li>
        <li>Merqury Version (String)</li>
        <li>Mlst Scheme (String)</li>
        <li>Mlst Seqtype (String)</li>
        <li>Mlst Alleles (String)</li>
        <li>FastQC R1 Html (File)</li>
        <li>FastQC R2 Html (File)</li>
        <li>FastQC R1 Pass Warn Fail (String)</li>
        <li>FastQC R2 Pass Warn Fail (String)</li>
        <li>FastQC R1 Total Sequences (String)</li>
        <li>FastQC R1 Total Bases (String)</li>
        <li>FastQC R1 Poor Quality (String)</li>
        <li>FastQC R1 Sequence Length (String)</li>
        <li>FastQC R1 Gc Content (String)</li>
        <li>FastQC R2 Total Sequences (String)</li>
        <li>FastQC R2 Total Bases (String)</li>
        <li>FastQC R2 Poor Quality (String)</li>
        <li>FastQC R2 Sequence Length (String)</li>
        <li>FastQC R2 Gc Content (String)</li>
        <li>FastQC Version (String)</li>
    </ul>
</div>

## Task Wdls

### \_\_ Task Wdl

#### Description:

#### Docker:

#### Files Produced:
