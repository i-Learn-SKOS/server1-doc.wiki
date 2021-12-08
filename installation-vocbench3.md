# Installation (VocBench3)


The following sequence of instructions installs [VocBench3](http://vocbench.uniroma2.it/) on Ubuntu 18.04, assuming java-8-openjdk-amd64
was installed earlier and is the default java alternative.

```bash
cd ~
wget https://bitbucket.org/art-uniroma2/vocbench3/downloads/vocbench3-7.0.0_full.zip
cd /opt
sudo mkdir vocbench3-7.0.0_full
cd vocbench3-7.0.0_full
sudo unzip ~/vocbench3-7.0.0_full
cd ..
sudo ln -s vocbench3-7.0.0_full vocbench3
cd vocbench3/semanticturkey-7.0/bin
sudo chmod +x karaf setenv shell start status stop
```

Note that VocBench3 is not installed as a permanently running service.
It only runs during execution of the following command:

```bash
sudo /opt/vocbench3/semanticturkey-7.0/bin/karaf
```
