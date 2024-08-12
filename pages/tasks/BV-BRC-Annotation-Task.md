## Description:

This task submits an assembly to BV-BRC for annotation and AMR analysis.

Steps

1. Logs into BV-BRC

2. Submits [complete genome analysis](https://www.bv-brc.org/docs/cli_tutorial/command_list/p3-submit-CGA.html) job to BV-BRC, waits for completion

3. Copies output from BV-BRC to wdl

## Docker:

[andrewrlapointe/bvbrc](https://hub.docker.com/repository/docker/andrewrlapointe/bvbrc/general)

This docker includes the BV-BRC CLI as well as custom scripts to manage moving files to and from the BV-BRC workspace.

BV-BRC CLI Documentation found [here](https://www.bv-brc.org/docs/cli_tutorial/).

## Files Produced:

- bvbrc_cga_output/FullGenomeReport.html
- bvbrc_cga_output/GenomeReport.html
- bvbrc_cga_output/annotation.xls
