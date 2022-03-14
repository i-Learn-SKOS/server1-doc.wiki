# Documentation about i-Learn server 1

This wiki is about the installation and configuration of a first server (server 1) that can run
tools and apps used or created by IDLab, in the context of the  i-Learn project.

> The information provided in this wiki depends on the following common **IDLAB SPECIFIC** assumptions.
> Replace with your alternatives when reconstructing.
> - the server name is **ilearn**
> - the server's DNS name for external access is **ilearn.ilabt.imec.be**
> - the fact that **the server's sensitive access is only possible from within the IDLab VPN**
> - the server's DNS name inside the IDLab VPN is **ilearn.privatedmz**
> - the fact that **the server is behind a reverse proxy**
> - the fact that **a gitlab server with docker image registry capabilities is at our disposal** to store docker images create in this project

> Next to the production server described above, there is also a development server.
> Replace all occurrences of **ilearn** with **ilearn-dev** when using the development server.
> One thing will work on the development server: URI dereferencing of concepts defined in the namespace `http://ilearn.ilabt.imec.be`.
> These will go to the production server anyway...
> 
## Installation and setup

* [Server info](server-info)
* [Installation (generic)](installation-generic)
* [Installation (Skosmos)](installation-skosmos)
* [Installation (Apache)](installation-apache)
* [Setting up Linked Data Publising (Skosmos)](setting-up-linked-data-publishing)
* [Setting up a Public SPARQL Endpoint (Skosmos)](setting-public-sparql-endpoint)
* [Modifying the dataset](modifying-dataset)
* [Installation (docker)](installation-docker)
* [Running docker(s)](running-dockers)
* Optional: [Installation (VocBench3)](installation-vocbench3)

## User guides

* Optional: [Using VocBench3](using-vocbench3)

## Summary of installed services

### Globally available
* Skosmos web interface: <https://ilearn.ilabt.imec.be/Skosmos/>
* Fuseki SPARQL endpoint: <https://ilearn.ilabt.imec.be/skosmos/sparql>
* skos API web interface: <https://ilearn.ilabt.imec.be/skos-api>
* skos API query endpoints (example: GraphQL-LD): <https://ilearn.ilabt.imec.be/skos-api/v1/graphqlld>

### Available inside IDLab VPN only
* Fuseki web interface: <http://ilearn.privatedmz:3030>
* Vocbench web interface (optional): <http://ilearn.privatedmz:1979/vocbench3/>
