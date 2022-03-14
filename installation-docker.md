# Installation (docker)

Straightforward installation, according to https://docs.docker.com/engine/install/ubuntu/.

Resulting list of commands:
```shell script
sudo apt remove docker docker-engine docker.io containerd runc
sudo apt update
sudo apt install apt-transport-https ca-certificates curl gnupg-agent software-properties-common
curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo apt-key add -
sudo apt-key fingerprint 0EBFCD88
sudo add-apt-repository "deb [arch=amd64] https://download.docker.com/linux/ubuntu $(lsb_release -cs) stable"
sudo apt update
sudo apt-get install docker-ce docker-ce-cli containerd.io
sudo docker run hello-world
```

Note: due to the use of the docker run command option `--add-host=host.docker.internal:host-gateway` used in this project, docker server needs to be at least version 20.10.
