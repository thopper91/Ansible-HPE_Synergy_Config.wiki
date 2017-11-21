# Required SDKs, Tools and Environment Variables

Here are a list of SDKs or plugins required to complete all or most of the Playbooks in this repository. 'sudo' installs the tool globally. Without it, then the tool will only download to the local user

### OpenSSH
```yml
$ sudo apt-get install openssh-server
$ sudo service ssh status
```

### Ansible
```yml
$ sudo apt-get install libssl-dev
$ sudo pip install ansible
```
To check version:  ```$ pip list ```

### Python and Pip
```yml
$ sudo apt-get install python python-pip
```
To check versions:
```yml
$ python --version
$ pip --version
```
### unzip
This tool is to literally unzip downloaded packages with the extension of '.zip'
```yml
$ sudo apt-get install unzip
```
To check version: ```$ pip list ```

### HP OneView
First the packages need to be downloaded
```yml
$ wget https://github.com/HewlettPackard/python-hpOneView/archive/master.zip
$ wget https://github.com/HewlettPackard/oneview-ansible/archive/master.zip
```
Then rename the packages to something sensible (otherwise they will be the same). I chose ansible-master.zip and python-master.zip. Whatever they are named, now they need to be unzipped
```yml
$ unzip python-master.zip
$ unzip ansible-master.zip
```
Now to install
```yml
$ cd python-hpOneView-3.2.2/ #Or whatever the python one is called after unzipping
$ sudo pip install .
```
To check version: ```$ pip list ```

### HP ICsp
```yml
$ git clone https://github.com/HewlettPackard/python-hpICsp.git
$ cd python-hpICsp
$ sudo pip install .
```
To check version: ```$ pip list ```

### HP ILO
The HP ILO module is required to attach an ISO to a profile
```yml
$ sudo add-apt-repository ppa:dennis/python
$ sudo apt-get update
$ sudo apt-get install python-hpilo
```
To check version: ```$ pip list ```

### Change Environment Variables
Both paths need to be exported otherwise the modules will not work properly
```json
$ export ANSIBLE_LIBRARY=/home/hoppert/oneview-ansible-master/library/
$ export PYTHONPATH=/home/hoppert/python-hpOneview-master:/home/hoppert/oneview-ansible-master/library
```