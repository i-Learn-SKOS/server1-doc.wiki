# Modifying the dataset

How to add, disable, delete, update vocabularies.

The documentation below handles Skosmos and Apache Jena Fuseki environments and actions.
In a setup not using Skosmos, simply skip the Skosmos related sections.

## Environment (Fuseki)

For each [Fuseki dataset](http://ilearn.privatedmz:3030/dataset.html), Fuseki provides one SPARQL endpoint.

Skosmos displays vocabularies of the Fuseki dataset named `skosmos`.

The SKOS api application supports multiple versions of the vocabularies. 
- The latest version is read from the Fuseki dataset named `skosmos`.
- Previous versions are read from Fuseki datasets such as `skosmosV1`.

In any dataset, vocabularies can be stored in **named graphs**.

In addition, one vocabulary can be stored in the **default graph**.

The SKOS api application reads the **default graph**.

## Environment (Skosmos)

In order to be visible in [Skosmos](http://ilearn.ilabt.imec.be/Skosmos/), a vocabulary must be described in
`/var/www/html/Skosmos/config.ttl`, as shown in the snippet below for the example vocabularies:
```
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
```

The property `skosmos:sparqlGraph` of a vocabulary must match the graph name of the vocabulary in the Fuseki dataset.

More properties are explained [here](https://github.com/NatLibFi/Skosmos/wiki/Vocabularies). Examples already used:
- `skosmos:groupClass skos:Collection ;` results in a 'Groups' tab, showing the skos:Collections and their members.

## Add a vocabulary to Fuseki

Have a vocabulary available as an RDF file (e.g. in Turtle format) on your local computer.

Upload the file to a named graph (or the default graph) in [Fuseki](http://ilearn.privatedmz:3030/dataset.html), tab `upload files`.
By convention, the name (of a named graph) is the vocabulary's URI namespace, e.g. `http://ilearn.ilabt.imec.be/vocab/trm/`.

* Always check if the named graph (or the default graph) is not in use yet. This can be found in the `edit` tab: `list current graphs`.
* If the named graph name (or the default graph) is in use, the vocabulary may have been added earlier and should be deleted first in order to avoid inconsistencies.
  *  See "Delete a vocabulary from Fuseki" below.
* Note that a trailing `#` sign, if any, is excluded from the graph name by Fuseki. Hint: avoid such URI namespaces if possible.

## Add a vocabulary to Skosmos

Make sure the vocabulary is present in Fuseki.

Add an entry to `/var/www/html/Skosmos/config.ttl`, below `# Skosmos vocabularies`,
to describe and link the new vocabulary, e.g.: 
```
:myway a skosmos:Vocabulary, void:Dataset ;
    dc:title "Alle concepten gecombineerd"@nl ;
    skosmos:shortName "MYWAY";
    dc:subject :cat_myway ;
    void:uriSpace "http://ilearn.ilabt.imec.be/vocab/";
    skosmos:language "nl";
    skosmos:defaultLanguage "nl";
    skosmos:showTopConcepts true ;
    skosmos:fullAlphabeticalIndex true ;
    skosmos:groupClass skos:Collection ;
    void:sparqlEndpoint <http://localhost:3030/skosmos/sparql> .
```

The property `skosmos:groupClass` is only needed if the "Groups" tab is wanted in the display.

The property `skosmos:sparqlGraph` is the link from Skosmos to the Fuseki graph. Delete this triple to refer to the default graph.

The property `dc:subject` must have an object that is defined lower in the file, e.g.:
```
:cat_myway a skos:Concept ;
    skos:topConceptOf :categories ;
    skos:inScheme :categories ;
    skos:prefLabel "MyWay concepts"@en,
        "MyWay concepten"@nl
.
```

## Disable a vocabulary in Skosmos

* Temporary: prepend all lines of the vocabulary entry in `/var/www/html/Skosmos/config.ttl` with a comment sign `#`.

* Permanently: remove the entire vocabulary entry from `/var/www/html/Skosmos/config.ttl`.

## Delete a vocabulary from Fuseki

In [Fuseki](http://ilearn.privatedmz:3030/dataset.html), tab `query`:
* Type the following in the SPARQL ENDPOINT field: `/skosmos/update`.
* Type the following query (example): `DROP GRAPH <http://www.example.com/termenlijst/>` or for the default graph: `DROP DEFAULT`.
* Execute the query ("Run" arrow to the right).
* Initial graphs that were deleted this way: `http://skos.um.es/unescothes/`, `http://zbw.eu/stw/`.

## Update a vocabulary in Fuseki

Update = delete + add.

## Update a vocabulary in Skosmos

Updates to the vocabulary entry in `/var/www/html/Skosmos/config.ttl` are effective as of next requests.

