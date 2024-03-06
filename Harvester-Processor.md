# Processor for Searching and Downloading Sentinel Data

## Harvested Processor

The "Harvested Processor" module simplifies the often complex process of searching for Sentinel satellite metadata. Recognizing the varied area coverage, download times, archives, and other differences across data hubs, we have chosen to integrate with the Copernicus dataspace for data retrieval. This decision ensures users have access to a comprehensive and reliable source for Sentinel data. For more sophisticated searching, check the Umbrella Sentinel Access Point application (http://umbrella.beyond-eocenter.eu/)

### Key Features:

- **Comprehensive Search:** Leverages the extensive satellite data archives available through the Copernicus dataspace, offering users a wide range of imagery options.
- **Customized Queries:** Users can specify their search criteria based on bounding box (bbox), sensing start date, and sensing end date, among other parameters, allowing for highly targeted data retrieval.
- **Ease of Use:** Through integration with Docker, users can run the Harvester Processor with minimal setup, directly passing their search parameters as arguments to the Docker container.

### Prerequisites:

- **Copernicus Registration:** Users must be registered with the Copernicus Open Access Hub to access and download the data. Registration is free and can be completed on the [Copernicus Open Access Hub website](https://scihub.copernicus.eu/).

### Using the Harvested Processor:

To use the Harvested Processor, users should first ensure they have Docker installed and configured on their machine. Then, they can pull and run the Docker image of the EO Processors, specifying their search criteria through command-line arguments:

```bash
docker run -it --rm \
    -e username='your_username' \
    -e password='your_password' \
    -e bbox 'minLon,minLat,maxLon,maxLat' \
    -e startDate 'YYYY-MM-DD' \
    -e endDate 'YYYY-MM-DD' \
    -e cloudCover 'maxCloudCover(0-100)'
    yourdockerhub/yourimagename:tag \
```

Replace your_username and your_password with your Copernicus Dataspace Ecosystem (https://dataspace.copernicus.eu/) credentials, and adjust the --bbox, --start_date, and --end_date parameters according to your specific search requirements. The yourdockerhub/yourimagename:tag should be replaced with the actual path and tag of the EO Processors Docker image.

This module is designed to be both powerful and user-friendly, addressing the common challenges associated with searching for satellite metadata and making it more accessible for a broad range of applications in remote sensing and Earth observatio
