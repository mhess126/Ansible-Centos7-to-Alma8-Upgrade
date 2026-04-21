Prep Steps for Centos7 -> Alma Upgrade with Ansible

# Setup on Ubuntu

### install pyenv 

**Dependencies**
> sudo apt install -y make build-essential libssl-dev zlib1g-dev \
> libbz2-dev libreadline-dev libsqlite3-dev wget curl llvm \
> libncursesw5-dev xz-utils tk-dev libxml2-dev libxmlsec1-dev \
> libffi-dev liblzma-dev git

### Run pyenv install script
> curl https://pyenv.run | bash

*Update PATH*
> echo 'export PYENV_ROOT="$HOME/.pyenv"' >> ~/.bashrc
> echo '[[ -d $PYENV_ROOT/bin ]] && export PATH="$PYENV_ROOT/bin:$PATH"' >> ~/.bashrc
> echo 'eval "$(pyenv init -)"' >> ~/.bashrc

### Install python 2.7.18
> pyenv install 2.7.18

### Create venv
> pyenv virtualenv 2.7.18 v2.7.18

### Activate venv
> pyenv activate v2.7.18

### Install downgraded requests dependency that resolves a ValueError referencing charset-normalizer package
> pip2.7 uninstall requests
> pip2.7 install --ignore-installed 'requests==2.11.1'

### Install ansible 2.9.27
> pip2.7 install ansible==2.9.27

### Install ansible add-ons:

*Needs an old version or you get syntax errors*
> ansible-galaxy collection install community.general:==4.8.2 --force

### Copy hosts.ini.template to hosts.ini and fill in hosts you want to update

### Prove ansible is working:
> ansible linuxservers -i hosts.ini -m ping

### Run playbook (dry run)
> ansible-playbook --check --diff -i hosts.ini site.yml -vvv

### ok for real
> ansible-playbook -i hosts.ini site.yml -vvv | tee -a centos_to_ansible.log
> ansible-playbook --skip-tags preupgrade,upgrade -i hosts.ini site.yml -vvv | tee -a centos_to_ansible.log

## FYIs

- At least 20GB free space is needed on the Centos target / partition

- Tested against a centos7 VM installed from minimal ISO
CentOS-7-x86_64-Minimal-2009.iso
https://img.cs.montana.edu/linux/centos/7.9.2009/isos/x86_64/

- All repo configuration under /etc/yum.repos.d/ is blown away save for what ansible copies over. Check the repo config before running on any new server and add necessary repos to the Ansible config

- Docker-ce install automation is necessary after Alma upgrade is complete.  I don't think podman is a viable drop in replacement, particularly for docker-in-docker scenarios

## For Apple silicon mac users

Running Ansible against Centos7.9 requires old builds of Python and Ansible. These old packages are temperamental, prone to conflicts. There are build issues scattered throughout the patch version updates. On Apple silicon it is necessary to build a really old version of the cryptography package. It relies on openssl 1.1. Macports is the best way I found to install it. USE PYENV. The commands below were tested on an M5 Max running Tahoe 26.4.1:

>pyenv install 2.7.18
>
>pyenv virtualenv 2.7.18 v2.7.18
>
>pyenv activate v2.7.18
>
>sudo port install openssl11
>
>export LDFLAGS="-L/opt/local/libexec/openssl11/lib"
>export CPPFLAGS="-I/opt/local/libexec/openssl11/include"
>export CFLAGS="-I/opt/local/libexec/openssl11/include"
>
>pip2.7 install --no-cache-dir cryptography==3.3.2
>
>pip2.7 install "pyyaml<5.4"
>pip2.7 install --upgrade "setuptools<45" "wheel<0.30"
>pip2.7 install "setuptools<45" "wheel<0.30" "cython<3.0"
>
>pip2.7 install ansible==2.9.27
>
>ansible-galaxy collection install --ignore-certs community.general:==4.8.2 --force
