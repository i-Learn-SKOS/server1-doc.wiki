# The final dataset

## Graphs in Fuseki

![Final graphs in Fuseki](final-graphs-in-fuseki.png)

| Graph name | Source |
| ---------- | ------ |
| (default) | <https://github.com/i-Learn-SKOS/conceptschemes/blob/main/schemes/combined-inferred.ttl> |
| `https://w3id.org/onderwijs-vlaanderen/id/vak/` | <https://github.com/i-Learn-SKOS/common-conceptschemes/blob/main/common/schemes/vak-norelated-final.skos.ttl> |
| `https://w3id.org/onderwijs-vlaanderen/id/structuur/` | <https://github.com/i-Learn-SKOS/common-conceptschemes/blob/main/common/schemes/onderwijsstructuur-final.skos.ttl> |

## Skosmos configuration

See file `var/www/html/Skosmos/config.ttl` in the non-Wiki part of this repository.

> Note the correspondence between the Fuseki graph names and the `skosmos:sparqlGraph` values in that file.

## URI dereferencing with Skosmos

The following rewrite rules in file `etc/apache2/sites-available/001-443-no-ssl.conf` make URI dereferencing with Skosmos work:

```text
RewriteRule ^/vocab/(.*) http://ilearn.ilabt.imec.be/Skosmos/entity?uri=http://ilearn.ilabt.imec.be/vocab/$1 [P]
RewriteRule ^/onderwijs-vlaanderen/(.*) http://ilearn.ilabt.imec.be/Skosmos/entity?uri=https://w3id.org/onderwijs-vlaanderen/$1 [P]
```

(Where `http://ilearn.ilabt.imec.be/Skosmos` is the base of our Skosmos installation).

The `https://w3id.org/onderwijs-vlaanderen/...` URIs point to our Skosmos installation via this configuration file: <https://github.com/perma-id/w3id.org/blob/master/onderwijs-vlaanderen/.htaccess>.
