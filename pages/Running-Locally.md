# Running Locally

## Overview

The CAMRA pipeline is based on the workflow description language (wdl). This language allows for easy management of workflow inputs, tasks, and outputs.
These wdls utilize docker containers to run various tools without needing to install them directly.

<div align="center">
<!-- workflow.drawio.svg in images -->
<img alt="Diagram of wdl code data flow" src="https://github.com/user-attachments/assets/2b4484d9-2663-482a-bb6a-dc0b7849c576" />
</div>

## Dependencies

- Unix/Linux OS (Tested on MacOS and Ubuntu)

- Cromwell - [Install Docs](https://cromwell.readthedocs.io/en/latest/tutorials/FiveMinuteIntro/)

- Wombat - [Install Docs](https://www.wombatdialer.com/installation.jsp)

- Java 17 or later runtime environment - [Download](https://www.oracle.com/java/technologies/downloads/?er=221886#java22)

- Docker - [Download](https://www.docker.com/products/docker-desktop/)

- BV-BRC Account - [More Information](https://github.com/JCVenterInstitute/CAMRA/wiki/BVBRC-Login)

## Running Workflows

1. Clone the repository

   - `git clone https://github.com/JCVenterInstitute/CAMRA`

2. Create input JSON file. (See workflow description section for templates)

3. To run a workflow use the command:

   - `java -jar /path/to/cromwell-87.jar run --inputs /path/to/input.json /path/to/workflow.wdl`
