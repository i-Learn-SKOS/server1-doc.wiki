# Setting up Linked Data Publishing

Once you have a working SKOSMOS installation, we can use it to correctly publish the SKOS.
We follow https://github.com/NatLibFi/Skosmos/wiki/ServingLinkedData

## Setup apache reverse proxy
We already have apache installed, so we continue with that one

Be sure to have proxy enabled, we follow https://j2n.nl/blog/anchor-cms/index.php/posts/apache-rewrite-url-to-another-host

```shell
a2enmod proxy
a2enmod proxy_http
```

Set up the reverse proxy in the Apache config **/etc/apache2/sites-available/000-default.conf**

```
RewriteEngine On
RewriteRule ^/vocab/(.*) http://ilearn.ilabt.imec.be/Skosmos/entity?uri=http://ilearn.ilabt.imec.be/vocab/$1 [P]
```

Restart apache

```shell
service apache2 restart 
```

### Result
URI's starting with `http://ilearn.ilabt.imec.be/vocab/` are rendered by our Skosmos endpoint.

### Remark
See also [here](installation-apache.md#https) for https enhancement of this principle.

## Adapt SKOS concept scheme base URIs

**If needed, adapt your SKOS concept scheme so that all URIs start with `http://ilearn.ilabt.imec.be/vocab/`.**
