## Overview
Welcome to the EO Processors for Sentinel Data wiki! This project is dedicated to facilitating the search, download, pre and post processing of satellite (Sentinel, MODIS etc) data for various Earth observation applications. Designed to streamline workflows for researchers, developers, and hobbyists in remote sensing and geospatial analysis, our tools are now available as Docker images, making setup and execution even simpler.

## Processors
- [NOA Harvester](https://github.com/Agri-Hub/eoProcessors/tree/main/noa-harvester)
    Queries and Downloads data from various data source providers (Copernicus, Earthdata).
- [NOA PreProcess](https://github.com/Agri-Hub/eoProcessors/tree/main/noa-preprocess)
    Extracts Sentinel zip (SAFE files mostly) files, according to config file specifications (band, resolution)
- [NOA PostProcess](https://github.com/Agri-Hub/eoProcessors/tree/main/noa-postprocess-aggregate)
    - Performs aggregation functions on files located under same folder.
    - Performs histogram matching on files located under same folder.
    - Calculates difference vector on files under folder (currently performs monthly differences calculation)

## Table of Contents
1. [Getting Started](#getting-started)
2. [Installation](#installation)
   - [Using Docker](#using-docker)
3. [Modules Overview](#modules-overview)
4. [License](#license)
5. [Contact](#contact)

## Getting Started
This section provides a brief introduction to the project and its goals.

## Installation
In most cases, you can execute the processors either by a standalone cli script, or inside a container.
In all cases, you should have Python >= 3.11 installed and execute the processors in a virtual environment.
 
### Using Docker
We provide a Docker image for our EO processors to simplify installation and ensure consistency across different computing environments. Follow these steps to get started:

1. **Install Docker:** If you haven't already, [install Docker](https://docs.docker.com/get-docker/) on your machine.
2. **Pull the Docker Image:** Download the latest version of the EO processors Docker image with the following command:

```bash
docker pull yourdockerhub/yourimagename:tag
```

## Modules Overview