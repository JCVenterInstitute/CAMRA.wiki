# Running Locally
## Overview
The CAMRA pipeline is based on the workflow description language (wdl). This language allows for easy management of workflow inputs, tasks, and outputs.
These wdls utilize docker containers to run various tools without needing to install them directly.

<div align="center">
<img src="https://github.com/user-attachments/assets/2b4484d9-2663-482a-bb6a-dc0b7849c576" />
</div>

## Dependencies

## Running Workflows

Each workflow needs an input JSON file.

To run a workflow use the command:

`java -jar /path/to/cromwell-87.jar run --inputs /path/to/input.json /path/to/workflow.wdl`




