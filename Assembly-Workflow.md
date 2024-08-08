## Workflow Wdl

### Description:

The assembly workflow leverages the BV-BRC CLI and custom scripts to automate converting reads into complete genome assemblies. This workflow removes the need to manage BV-BRC files/workspaces, or interact with the program beyond giving initial inputs.

To read more about BV-BRC's assembly tool go to [their documentation](https://www.bv-brc.org/docs/tutorial/genome_assembly/assembly.html)

### Inputs:

- BV-BRC Username (string)
- BV-BRC Password (string)
- Sample Name (string)
- Read 1 (filepath)
- Read 2 (filepath)

### Input JSON Template:

```
{

  "genome_assembly.read1": "/path/to/read1.fastq.gz",

  "genome_assembly.read2": "/path/to/read2.fastq.gz",

  "genome_assembly.sample_name": "SampleName",

  "genome_assembly.BVBRC_user": "username",

  "genome_assembly.BVBRC_password": "password"

}
```

### Output:

- Assembly (file)
  - Assembly file compressed with Gzip
- Assembly Bandage Plot (file, SVG)
- Contigs Workspace Path (string)
  - This filepath is the location of the assembly on the BV-BRC workspace. Needed for the Annotation Workflow
- Timestamp (integer)
  - Marks the time that the assembly job was submitted. Only needed for file management in the Annotation Workflow
- Contig Fasta File Size (integer)
- Number Reads (integer)
- Average Read Length (float)
- Average Read Depth (float)
- Contigs Above Threshold (integer)
- Contigs Below Threshold (integer)

## Task Wdls

### BV-BRC Task Wdl

#### Description:

This task:

1. Logs into BV-BRC

1. Submits [assembly job](https://www.bv-brc.org/docs/cli_tutorial/command_list/p3-submit-genome-assembly.html), waits for completion

1. Copies output from BV-BRC to wdl

1. Scans output for desired values

1. Compresses assembly file with Gzip

#### Docker:

[andrewrlapointe/bvbrc](https://hub.docker.com/repository/docker/andrewrlapointe/bvbrc/general)

#### Files Produced:

- <sample_name>\_assembly_graph.plot.svg
- <sample_name>\_AssemblyReport.html
- <sample_name>\_contigs.fasta.gz
- <sample_name>\_run_details.json
- contigs_workspace_path.txt
- timestamp.txt
- num_reads.txt
- average_read_depth.txt
- contigs_above_threshold.txt
- contigs_below_threshold.txt
- average_read_length.txt
- contig_fasta_file_size.txt
