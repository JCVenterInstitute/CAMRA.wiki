## Description:

This task assembles the input reads into an assembly using the BV-BRC CLI tools.

Steps

1. Logs into BV-BRC

1. Submits [assembly job](https://www.bv-brc.org/docs/cli_tutorial/command_list/p3-submit-genome-assembly.html), waits for completion

1. Copies output from BV-BRC to wdl

1. Scans output for desired values

1. Compresses assembly file with Gzip

## Docker:

[andrewrlapointe/bvbrc](https://hub.docker.com/repository/docker/andrewrlapointe/bvbrc/general)

This docker includes the BV-BRC CLI as well as custom scripts to manage moving files to and from the BV-BRC workspace.

BV-BRC CLI Documentation found [here](https://www.bv-brc.org/docs/cli_tutorial/).

## Files Produced:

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
