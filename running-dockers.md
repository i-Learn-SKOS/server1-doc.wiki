# Running docker(s)

This page is relevant for deploying and running the SKOS api, as it runs as a docker container on the server.

## Setup apache reverse proxy so that the docker(s) can be accessed from the outside world through port 80

Be sure to have proxy enabled

```shell
a2enmod proxy
a2enmod proxy_http
```

Set up the reverse proxy in the Apache config **/etc/apache2/sites-available/000-default.conf**

```
RewriteEngine On
AllowEncodedSlashes NoDecode
# This is for the skos-api docker:
ProxyPass "/skos-api" "http://localhost:3000/skos-api" nocanon
```

Make changes effective

```shell
service apache2 restart 
```

> Note that in order for this to work from the public address space, in case a reverse proxy server is in front of this server,
> that reverse proxy server must be configured:
> - in case of apache: with the same directive `AllowEncodedSlashes NoDecode` and ProxyPass option `nocanon` as above
> - in case of nginx: using `proxy_pass http://<IP address>$request_uri;`

### Result
- The SKOS api is publicly available at http://ilearn.ilabt.imec.be/skos-api
- request URLs left unchanged, so that URIs encoded in the path are preserved

## Docker actions

### Update image(s) and run container(s)

> This is **IDLAB SPECIFIC** because of the assumed docker image registry capabilities of our gitlab server.

> When logging in to the gitlab.ilabt.imec.be docker registry, you'll be asked for your username and password (= gitlab personal access token with at least read_registry scope). 

***Option 1: Individual commands (for illustration only; prefer Option 2)***

Shown here for the SKOS api.

Get latest image and run it (assuming any previous run was stopped; see [below](#docker-cleanup)):

```shell script
# login; you'll need a gitlab personal access token (see https://gitlab.ilabt.imec.be/help/user/profile/personal_access_tokens.md)
sudo docker login gitlab.ilabt.imec.be:4567
# get the image
sudo docker pull gitlab.ilabt.imec.be:4567/knows/projects/i-learn/skos-api:latest
# start it (and make it survive a system reboot)
sudo docker run -d -p 3000:3000 --add-host=host.docker.internal:host-gateway --restart unless-stopped gitlab.ilabt.imec.be:4567/knows/projects/i-learn/skos-api:latest
# test it
curl localhost:3000
# bye
sudo docker logout gitlab.ilabt.imec.be:4567
```

***Option 2: Using our bash script (Recommended)***

A script `update-containers.sh` is available in the repository associated to this wiki.

The script handles cleanup, images update and containers start for all applicable images.

Clone that repo on the server and execute the script there.

### Docker cleanup

Stop a container:

```shell script
sudo docker ps
# select appropriate <CONTAINER_ID> from first column of previous command's output
sudo docker stop <CONTAINER_ID>
```

Clean up stopped containers and unused images:

```shell script
sudo docker container ls -a
# select appropriate <CONTAINER_ID> from first column of previous command's output
sudo docker container rm <CONTAINER_ID>
sudo docker images
# select appropriate <IMAGE_ID> from third column of previous command's output
sudo docker rmi <IMAGE_ID>
```


