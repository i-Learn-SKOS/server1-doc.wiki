# Installation (Skosmos)

## Expected result

* Fuseki SPARQL server installed
  * Through-the-web configuration interface: http://ilearn.privatedmz:3030/ (when connected via IDLab VPN)
* Skosmos application installed with example contents
  * User interface: http://ilearn.ilabt.imec.be/Skosmos/
* Optimisation
  * using APC only   

## Instructions

The installation is based on the [official installation tutorial of Skosmos](https://github.com/NatLibFi/Skosmos/wiki/InstallTutorial),
of which a local copy was taken on the day of installation (July 27, 2020).

**To repeat installation, consult [that local copy](installation-skosmos-official-tutorial),
but for every paragraph, take into account what's written below under the corresponding heading.**

# SSH access to virtual host

Described actions not needed. The package was installed already and we can ssh with our own account (with sudo rights),
as set up in our [generic installation](installation-generic).

# Install Apache Jena Fuseki

## Install Java 8

## Install Fuseki

## Create a Fuseki system user

## Create directories for Fuseki configuration and databases

## Make Fuseki start automatically at boot

### Create the systemd script

### Check that Fuseki starts up using the systemd script

### Add Fuseki as a system service

# Create and load vocabularies database

## Create and configure a database and text index

Complete the procedure as described for the database named **skosmos**.

> The latest database version is named **skosmos** by convention.
> For every previous version of the database that is kept, repeat the procedure,
> but replace **skosmos** with **skosmosVx** (where x is the version number).

Option A below was chosen.


### A. Creating the database using the Fuseki web interface

The page to open in your browser is http://ilearn.privatedmz:3030/ in our case and it only works when connected via IDLab VPN.

The instruction about the lines to be modified in `/etc/fuseki/shiro.ini` is unclear.
Modify two lines as follows (new contents shown):
```ini
##/$/** = localhostFilter
/$/** = anon
```
To restart fuseki:
```bash
sudo systemctl restart fuseki
```

Now, when refreshing the page, the options to add a new dataset are enabled. Create the dataset as instructed.

### B. Creating the database from the command line

## Creating a text index

## Load data

Install unzip (we may not need it here, but composer.phar needs it below anyway):
```bash
sudo apt install unzip
```

It's OK to download and unzip the mentioned files on your local computer.

Option A below was chosen.

### A. Loading data using the Fuseki web interface

Browse http://ilearn.privatedmz:3030/.

Select the mentioned .ttl files on your local computer.

### B. Loading data using the command line 

# Install Skosmos and its requirements

## Install Apache and PHP

Verify from your local computer connected via IDLab VPN that Apache is running
by browsing http://ilearn.privatedmz.

Also verify from outside the IDLab VPN that the reverse proxy configured by iLabt is working,
by browsing http://ilearn.ilabt.imec.be.

The setting for the timezone is not located in `/etc/php/7.2/cli/conf.d/timezone.ini`
but in `/etc/php/7.2/cli/php.ini` and can be set to: 
```
date.timezone="Europe/Brussels"
```

## Configure Apache for Skosmos

Note that the latest apache configuration file(s) are saved in the repo accompanying this wiki.

## Install Skosmos

No need to install git; it is pre-installed.

It's a good idea to omit the `--no-dev`, so:
```bash
sudo php composer.phar install
```

## Configure Skosmos

We'll add Dutch as well.

These are the relevant commands to execute on the server:
```
sudo locale-gen nl_BE.utf8
sudo apt install gettext
sudo apt install php-gettext
sudo systemctl restart apache2.service
```

There's a Dutch translation file available, but it contains a few immediately visible typos.
Fix as follows:
```
# go to translation directory of installed Skosmos
cd /var/www/html/Skosmos/resource/translations
# save original source file and compiled file
sudo cp skosmos_nl.po skosmos_nl.po.dist
sudo cp nl/LC_MESSAGES/skosmos.mo nl/LC_MESSAGES/skosmos.mo.dist
# edit source file (do your changes, save and exit)
sudo vim skosmos_nl.po
# compile (extracted commands from script trans_script in this directory) 
sudo msgfmt skosmos_nl.po
sudo mv messages.mo nl/LC_MESSAGES/skosmos.mo
# restart apache to make changes effective
mavbraba@ilearn:/var/www/html/Skosmos/resource/translations$ sudo systemctl restart apache2.service 
```

At the end of this initial configuration, `config.ttl` looks like below.

Following changes were done:
- all as stated in [our local copy of the official Skosmos tutorial](installation-skosmos-official-tutorial)
- added nl_BE.utf8 to languages
- added some labels in @nl
- removed external endpoint and vocabularies

```
@prefix void: <http://rdfs.org/ns/void#> .
@prefix rdf: <http://www.w3.org/1999/02/22-rdf-syntax-ns#> .
@prefix rdfs: <http://www.w3.org/2000/01/rdf-schema#> .
@prefix owl: <http://www.w3.org/2002/07/owl#> .
@prefix xsd: <http://www.w3.org/2001/XMLSchema#> .
@prefix dc: <http://purl.org/dc/terms/> .
@prefix foaf: <http://xmlns.com/foaf/0.1/> .
@prefix wv: <http://vocab.org/waiver/terms/norms> .
@prefix sd: <http://www.w3.org/ns/sparql-service-description#> .
@prefix skos: <http://www.w3.org/2004/02/skos/core#> .
@prefix skosmos: <http://purl.org/net/skosmos#> .
@prefix isothes: <http://purl.org/iso25964/skos-thes#> .
@prefix mdrtype: <http://publications.europa.eu/resource/authority/dataset-type/> .
@prefix : <#> .

# Skosmos main configuration

:config a skosmos:Configuration ;
    # SPARQL endpoint
    # our one and only active endpoint
    skosmos:sparqlEndpoint <http://localhost:3030/skosmos/sparql> ;
    # use the dev.finto.fi endpoint where the example vocabularies reside
    # set to "JenaText" instead if you use Fuseki with jena-text index
    skosmos:sparqlDialect "JenaText" ;
    # whether to enable collation in sparql queries
    skosmos:sparqlCollationEnabled false ;
    # HTTP client configuration
    skosmos:sparqlTimeout 20 ;
    skosmos:httpTimeout 5 ;
    # customize the service name
    skosmos:serviceName "Skosmos" ;
    # customize the base element. Set this if the automatic base url detection doesn't work. For example setups behind a proxy.
    # skosmos:baseHref "http://localhost/Skosmos/" ;
    # interface languages available, and the corresponding system locales
    skosmos:languages (
        [ rdfs:label "en" ; rdf:value "en_GB.utf8" ]
        [ rdfs:label "nl" ; rdf:value "nl_BE.utf8" ]
    ) ;
    # how many results (maximum) to load at a time on the search results page
    skosmos:searchResultsSize 20 ;
    # how many items (maximum) to retrieve in transitive property queries
    skosmos:transitiveLimit 1000 ;
    # whether or not to log caught exceptions
    skosmos:logCaughtExceptions false ;
    # set to TRUE to enable logging into browser console
    skosmos:logBrowserConsole false ;
    # set to a logfile path to enable logging into log file
    # skosmos:logFileName "" ;
    # a default location for Twig template rendering
    skosmos:templateCache "/tmp/skosmos-template-cache" ;
    # customize the css by adding your own stylesheet
    skosmos:customCss "resource/css/stylesheet.css" ;
    # default email address where to send the feedback
    skosmos:feedbackAddress "" ;
    # email address to set as the sender for feedback messages
    skosmos:feedbackSender "" ;
    # email address to set as the envelope sender for feedback messages
    skosmos:feedbackEnvelopeSender "" ;
    # whether to display the ui language selection as a dropdown (useful for cases where there are more than 3 languages) 
    skosmos:uiLanguageDropdown false ;
    # whether to enable the spam honey pot or not, enabled by default
    skosmos:uiHoneypotEnabled true ;
    # default time a user must wait before submitting a form
    skosmos:uiHoneypotTime 5 ;
    # plugins to activate for the whole installation (including all vocabularies)
    skosmos:globalPlugins () .

# Skosmos vocabularies

:unesco a skosmos:Vocabulary, void:Dataset ;
    dc:title "UNESCO Thesaurus"@en ;
    skosmos:shortName "UNESCO";
    dc:subject :cat_general ;
    void:uriSpace "http://skos.um.es/unescothes/";
    skosmos:language "en", "es", "fr", "ru";
    skosmos:defaultLanguage "en";
    skosmos:showTopConcepts true ;
    skosmos:fullAlphabeticalIndex true ;
    skosmos:groupClass isothes:ConceptGroup ;
    void:sparqlEndpoint <http://localhost:3030/skosmos/sparql> ;
    skosmos:sparqlGraph <http://skos.um.es/unescothes/> .

:stw a skosmos:Vocabulary, void:Dataset ;
    dc:title "STW Thesaurus for Economics"@en ;
    skosmos:shortName "STW";
    dc:subject :cat_general ;
    void:uriSpace "http://zbw.eu/stw/";
    skosmos:language "en", "de";
    skosmos:defaultLanguage "de";
    void:sparqlEndpoint <http://localhost:3030/skosmos/sparql> ;
    skosmos:sparqlGraph <http://zbw.eu/stw/> .

:categories a skos:ConceptScheme;
    skos:prefLabel "Skosmos Vocabulary Categories"@en,
        "Skosmos Woordenlijst Categorieën"@nl
.

:cat_general a skos:Concept ;
    skos:topConceptOf :categories ;
    skos:inScheme :categories ;
    skos:prefLabel "Yleiskäsitteet"@fi,
        "Allmänna begrepp"@sv,
        "General concepts"@en,
        "Algemene concepten"@nl
.

mdrtype:THESAURUS a skos:Concept ;
    skos:prefLabel "Тезаурус"@bg, "Tezaurus"@cs, "Tesaurus"@da, "Thesaurus"@de, "Θησαυρός"@el, "Thesaurus"@en, "Tesaurus"@et, "Tesaurus"@fi, "Thésaurus"@fr, "Pojmovnik"@hr, "Tezaurusz"@hu, "Tesauro"@it, "Tēzaurs"@lv, "Tezauras"@lt, "Teżawru"@mt, "Thesaurus"@nl, "Tesaurus"@no, "Tezaurus"@pl, "Tesauro"@pt, "Tezaur"@ro, "Synonymický slovník"@sk, "Tezaver"@sl, "Tesauro"@es, "Tesaurus"@sv
.

mdrtype:ONTOLOGY a skos:Concept ;
    skos:prefLabel "Онтология"@bg, "Ontologie"@cs, "Ontologi"@da, "Ontologie"@de, "Οντολογία"@el, "Ontology"@en, "Ontoloogia"@et, "Ontologia"@fi, "Ontologie"@fr, "Ontologija"@hr, "Ontológia"@hu, "Ontologia"@it, "Ontoloģija"@lv, "Ontologija"@lt, "Ontoloġija"@mt, "Ontologie"@nl, "Ontologi"@no, "Struktura pojęciowa"@pl, "Ontologia"@pt, "Ontologie"@ro, "Ontológia"@sk, "Ontologija"@sl, "Ontología"@es, "Ontologi"@sv
.

```

Note that the latest `config.ttl` and the modified translation file are saved in the repo accompanying this wiki.

# Optimizing performance

## Measure response time

Benchmark results on our machine (original):

| Command                                                    | Average req./sec (4th run) |  
| ---------------------------------------------------------- | -------------------------- |
| `ab -n 100 http://localhost/Skosmos/unesco/en/page/C00926` | 13.97                      |                          
| `ab -n 100 http://localhost/Skosmos/stw/en/index`          | 1.94                       |

## Install APC

Benchmark results on our machine (APC active):

| Command                                                    | Average req./sec (4th run) |  
| ---------------------------------------------------------- | -------------------------- |
| `ab -n 100 http://localhost/Skosmos/unesco/en/page/C00926` | 17.39                      |                          
| `ab -n 100 http://localhost/Skosmos/stw/en/index`          | 2.02                       |

## Install Varnish

**Don't install!** See below why...

Benchmark results on our machine (APC + Varnish active):

| Command                                                    | Average req./sec (4th run) |  
| ---------------------------------------------------------- | -------------------------- |
| `ab -n 100 http://localhost/Skosmos/unesco/en/page/C00926` | 14.17                      |                          
| `ab -n 100 http://localhost/Skosmos/stw/en/index`          | 1.89                       |

Conclusion: **Varnish makes it worse in our case!**

Possible corrections:
* Skip the gzip step: results were not better!
* Give Varnish more cache memory (from 256M to 1G): results were not better!

Remark:

The offical tutorial's sentence to change Varnish's cache memory size in `/etc/default/varnish` is not
valid for systemd (active in Ubuntu 18.04).
Followed [this varnish documentation](https://docs.varnish-software.com/tutorials/configuring-systemd-services/).

Contents for new file `/etc/systemd/system/varnish.service.d/override.conf`:
```
[Service]
ExecStart=
ExecStart=/usr/sbin/varnishd -j unix,user=vcache -F -a :6081 -T localhost:6082 -f /etc/varnish/default.vcl -S /etc/varnish/secret -s malloc,1G
```

Activation of that override file:
```bash
sudo systemctl stop varnish
sudo systemctl daemon-reload
sudo systemctl start varnish
# check in the output for -s malloc,1G at end of command line
sudo systemctl status varnish | less
# check in the output for [EXTENDED]   /lib/systemd/system/varnish.service
sudo systemd-delta
```

**So finally:**

Undo installation of Varnish:
```bash
sudo apt purge varnish
sudo rm -rf /etc/systemd/system/varnish.service.d
```

Undo all changes from port 3030 to 6081 in `/var/www/html/Skosmos/config.ttl`.

