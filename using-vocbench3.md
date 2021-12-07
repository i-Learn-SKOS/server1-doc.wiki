# Using VocBench3


## Run it on the server (not as as service)

Login to the server.

### Option 1: simple (does not survive end of terminal session)

Start vocbench:
```bash
sudo JAVA_HOME=/usr/lib/jvm/java-8-openjdk-amd64 /opt/vocbench3/semanticturkey-7.0/bin/karaf
```

Stop vocbench: press `<ctrl-d>`.

### Option 2: with screen (survives end of terminal seesion)

Start a named screen session:
```bash
screen -S vocbench
```

Start vocbench:
```bash
sudo JAVA_HOME=/usr/lib/jvm/java-8-openjdk-amd64 /opt/vocbench3/semanticturkey-7.0/bin/karaf
```

Leave the screen session: press `<ctrl-a> d`.

If wanted, the terminal session can be terminated here and a new one can be started later. Vocbench continues working in the mean time.

Reattach the screen session:
```bash
screen -r vocbench
```

Stop vocbench: press `<ctrl-d>`.

Kill the screen session: press `<ctrl-a> k`.


## Access it from your local computer

Assumes you're connected via IDLab VPN.

Browse http://ilearn.privatedmz:1979/vocbench3.

## Working with the web application

Login as `admin@vocbench.com`, pwd `admin`. All work can be done as this user, but there's one disadvantage: preferences set for this user are not persistent. Create your own user (via **Administration**, a context menu popping up whe clicking the user avatar) to overcome...




### Creating a SKOS concept scheme project

To start working on a SKOS concept scheme that is not yet available in a VocBench3 project,
but is available in RDF, proceed as follows:
* Tab: Projects
* Create
  * Name: (Type a name, e.g. `Termenlijst`)
  * Data preloading: `Preload from local file`
    * Browse: (Select a local file from your computer, e.g. `termenlijst-schema.ttl`)
    * Format: `Turtle`
    * Click `Preload`. After loading, following fields should be read from the data:
      * Base URI: (e.g.: `http://ilearn.ilabt.imec.be/vocab/trm/`)
	  * Model: (e.g. `SKOS`)
	  * Lexicalisation: (e.g. `SKOS`)
  * Click `Create`, bottom right

To create a new SKOS concept scheme from scratch, proceed as follows:
* Tab: Projects
* Create
  * Name: (Type a name, e.g. `Termenlijst`)
  * Complete the other fields, similar to the preload results shown above.
  * Click `Create`, bottom right

***About the Base URI***

In order to obtain dereferencable URI's, it is important that the Base URI fulfills the requirements
given in [Setting up Linked Data Publising](setting-up-linked-data-publishing).

### Working on the SKOS concept scheme

Follow the [VocBench3 manual](http://vocbench.uniroma2.it/doc/), if needed.

### Exporting a SKOS concept scheme project to an RDF file

* Upper right drop down menu `Global Data Management`: select `Export Data`
* `Graphs to export`: select (e.g.: `http://ilearn.ilabt.imec.be/vocab/trm/`)
* `Deployment`: `Save to file`
* `Reformatter`: `RDF Serializing Exporter`
* `Export Format`: select (e.g. `Turtle`)
* Click `Submit`
* Download the resulting file





