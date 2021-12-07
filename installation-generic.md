# Installation (generic)

Started from a fresh install of Ubuntu 18.04.4 LTS.

Keep in mind that ssh access is only possible when connected via IDLab VPN.


## Create users with sudo rights

* Login from your local computer to this machine, as root (you'll need the root password):

```bash
ssh root@ilearn.privatedmz
```
 
* Create user(s); give sudo rights if applicable

```bash
# You'll have to provide a password at the prompt of next command
adduser <username> --gecos "Firstname Lastname"
adduser <username> sudo
```

* Logout from the rout account:
```bash
logout
```

* Let each user test his newly created account from his local computer:
```bash
ssh <username>@ilearn.privatedmz
```

* Let each user copy his public ssh key from hist local computer to this machine:

```bash
# Public key file example: id_rsa.pub 
ssh-copy-id -i ~/.ssh/id_rsa.pub <username>@ilearn.privatedmz
```

## Disable password authentication and root login

Modify next settings in `/etc/ssh/sshd_config`:
```
# Authentication:
PermitRootLogin No
PubkeyAuthentication yes
...
# Change to no to disable tunnelled clear text passwords
PasswordAuthentication no
```

Restart the ssh daemon to make changes effective.
```bash
sudo systemctl restart ssh.service
```
Close all your ssh sessions and login again to see the effect.

