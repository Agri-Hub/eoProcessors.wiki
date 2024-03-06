## Overview

The "Harvester Processor" module simplifies the often complex process of searching for Sentinel satellite metadata. Recognizing the varied area coverage, download times, archives, and other differences across data hubs, we have chosen to integrate with the Copernicus dataspace for data retrieval. This decision ensures users have access to a comprehensive and reliable source for Sentinel data. For more sophisticated searching, check the [Umbrella Sentinel Access Point application](http://umbrella.beyond-eocenter.eu/)

## Key Features

- **Comprehensive Search:** Leverages the extensive satellite data archives available through the Copernicus dataspace, offering users a wide range of imagery options.
- **Customized Queries:** Users can specify their search criteria based on bounding box (bbox), sensing start date, and sensing end date, among other parameters, allowing for highly targeted data retrieval.
- **Ease of Use:** Through integration with Docker, users can run the Harvester Processor with minimal setup, directly passing their search parameters as arguments to the Docker container.

## Prerequisites

- **Copernicus Registration:** Users must be registered with the Copernicus Dataspace Eco System to access and download the data. Registration is free and can be completed on the [Copernicus Dataspace Eco System](https://dataspace.copernicus.eu/).

## Using the Harvester Processor

To use the Harvested Processor, users should first ensure they have Docker installed and configured on their machine. Then, they can pull and run the Docker image of the EO Processors, specifying their search criteria through command-line arguments based on the Sentinel mission:

### Sentinel-2

```bash
docker run -it --rm \
    -e username='your_username' \
    -e password='your_password' \
    -e bbox 'minLon,minLat,maxLon,maxLat' \
    -e startDate 'YYYY-MM-DD' \
    -e endDate 'YYYY-MM-DD' \
    -e cloudCover 'maxCloudCover(0-100)'
    harvester_processor
```

### Sentinel-1 (Pending)

### Sentinel-3 (Pending)

### Sentinel-5p (Pending)

Replace your_username and your_password with your Copernicus Dataspace Ecosystem (https://dataspace.copernicus.eu/) credentials, and adjust the additional parameters (e.g. bbox, startDate, and endDate parameters) according to your specific search requirements. The harvester_processor should be enhanced with the actual path that the Docker image is stored.

