# Installation (Apache)

> Apache will be installed already, if [Skosmos is installed](installation-skosmos) before getting here.
> Here we document what's needed on top of that installation for further purposes.

## HTTPS

> This section is  **IDLAB SPECIFIC**, but might be an example for similar setups behind a reverse proxy.

This server is connected to the internet via a reverse proxy.

That proxy is configured so that every remote request to https://ilearn.ilabt.imec.be (SSL protocol) is passed to this server's
port 443 (no SSL protocol). The proxy has a valid CA signed certificate.

So, in order to support https requests, all we need to do is listen to port 443 in a VirtualHost with SSL engine off.

### Configuration

Create a new site configuration `/etc/apache2/sites-available/001-443-no-ssl.conf`, based on previous site configuration for http (`/etc/apache2/sites-available/000-default.conf`).

Modify `/etc/apache2/sites-available/000-default.conf` to `Redirect permanent "/" "https://ilearn.ilabt.imec.be/"`.

Note that both files mentioned are saved in the repo accompanying this repo.

Activate the new site:
```bash
sudo a2ensite 001-443-no-ssl
sudo systemctl restart apache2
```
