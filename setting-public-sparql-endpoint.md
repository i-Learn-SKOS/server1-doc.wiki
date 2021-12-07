# Setting up a Public SPARQL Endpoint

Out of the box, the Apache Jena Fuseki GUI can be reached at http://ilearn.privatedmz:3030.

In the GUI, one can execute a SPARQL query interactively for a given dataset.

As our dataset is named *skosmos*, the applicable SPARQL endpoint is at relative location */skosmos/sparql*, or at URL http://ilearn.privatedmz:3030/skosmos/sparql.

In order to make it possible to access this SPARQL endpoint from outside the IDLab VPN, we need some configuration.

Opening port 3030 in the firewall wouldn't be a great idea, because that would allow users that connect from outside to access the GUI and let them modify the dataset!

So below a more restrictive solution is given.

## Setup apache reverse proxy

Be sure to have proxy enabled

```shell
a2enmod proxy
a2enmod proxy_http
```

Set up the reverse proxy in the Apache config **/etc/apache2/sites-available/000-default.conf**

```
RewriteEngine On
ProxyPass "/skosmos/sparql" "http://localhost:3030/skosmos/sparql"
```

Make changes effective

```shell
service apache2 restart 
```

## Result
The SPARQL endpoint for the skosmos dataset is publicly available at http://ilearn.ilabt.imec.be/skosmos/sparql.
