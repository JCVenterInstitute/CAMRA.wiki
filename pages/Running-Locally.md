# Running Locally

## Overview

The CAMRA pipeline is based on the workflow description language (wdl). This language allows for easy management of workflow inputs, tasks, and outputs.
These wdls utilize docker containers to run various tools without needing to install them directly.

<div align="center">
<!-- workflow.drawio.svg in images -->
<img alt="Diagram of wdl code data flow" src="https://viewer.diagrams.net/?tags=%7B%7D&lightbox=1&highlight=0000ff&edit=_blank&layers=1&nav=1&title=Untitled%20Diagram.drawio.html#Uhttps%3A%2F%2Fdrive.google.com%2Fuc%3Fid%3D1DxcJyirmf2U5F1BduUOa6SEY_3Y_dbAD%26export%3Ddownload" />
</div>

## Dependencies

- Unix/Linux OS (Tested on MacOS and Ubuntu)

- Cromwell - [Install Docs](https://cromwell.readthedocs.io/en/latest/tutorials/FiveMinuteIntro/)

- Wombat - [Install Docs](https://www.wombatdialer.com/installation.jsp)

- Java 17 or later runtime environment - [Download](https://www.oracle.com/java/technologies/downloads/?er=221886#java22)

- Docker - [Download](https://www.docker.com/products/docker-desktop/)

## Running Workflows

1. Clone the repository

   - `git clone https://github.com/JCVenterInstitute/CAMRA`

2. Create input JSON file. (See workflow description section for templates)

3. To run a workflow use the command:

   - `java -jar /path/to/cromwell-87.jar run --inputs /path/to/input.json /path/to/workflow.wdl`
