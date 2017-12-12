<img src="https://blogs.missouristate.edu/cio/files/2016/06/ansible-logo.png" width="300"/>

Here documented is the layout to both folder and file structure to the repository. It states how the variables need to be declared, the configuration file, the role playbooks themselves and the folder structure.

## Repository structure
There are many ways to structure the Ansible repository, however this is the form I found worked well (when using native Ansible):
- Inventory folder (holds hosts file)
- Roles folder (all playbooks)
- ansible.cfg (sets default parameters)
- config.json (sets configuration details)
- TASK1.yml (Playbook to run specific set of tasks within the roles folder)
- TASK2.yml (Playbook to run specific set of tasks within the roles folder)

## CONFIG FILE:
The configuration file within this repository needs to be altered depending on your own environment but below is a skeleton file content to edit:
```yml
---
"ip": "0.0.0.0",
"image_streamer_ip": "0.0.0.1", #If an Image Stream has been installed
"credentials": {
    "userName": "Username",
    "password": "password"
    },
"api_version": 300
```
Remember this needs to be named as 'config.json' on the route level to our repository. The IP can be used instead of hostname.

## Hosts file (within Inventory folder)
Within this file, multiple hosts and groups of hosts can be added. They hold all ip/hostnames required to complete these tasks. Example:
```
[localhost]
127.0.0.1 ansible_connection=local
```
## VARIABLES:
There should be a variable folder for aech individual role. Its best practice to also potentially have a 'secrets' variable file which will hold all important login details. This could also be part of a group_vars folder aswell. An example for how the variable file can be setup is here:
```yml
Server_Profile_Name: 'Test Profile'
Serv_b1: 'Server Bay 1'
Network_Name: 'Test Network'
```
So the variable name first and within the single quote marks, the contents of that variable. This file needs to be called 'main.yml' otherwise Ansible will not read it. 

## Roles > tasks playbooks
Now these are very simple playbooks, they only require the tasks that are going to be executed. So as an example:
```yml
- name: Ensure that the User is present using the default configuration
  oneview_user:
#    config: "{{ config }}"
    state: present
    data:
      enabled: true
      category: "users"
      fullName: "{{ User_Fullname }}"
      userName: "{{ User_Username }}"
      password: "{{ User_Password }}"
      emailAddress: "{{ User_emailAddress }}" # Optional
      mobilePhone: "{{ User_mobilePhone }}" # Optional
      officePhone: "{{ User_officePhone }}" # Optional
      roles:
        - "Infrastructure administrator"
```
This has been taken from the "Create user" role and that is literally all that is needed. We have assigned the task a name and the work we want it to do directly under. In this case we want to create a new user within the OneView API with specific details enlisted within the variable file

Just like the variable file, this file also needs to be named 'main.yml' otherwise it will not be read. It's worth noting that all config lines have been edited out of the playbooks as in the end, we was using Ansible Tower which held all the configuration within. 

## Executable playbooks
All playbooks stored in this repository are executable if populated correctly. The layout of this repository allows us to break down the tasks individually and have a 'higher playbook' (as I have been referencing) to actually execute the tasks. These tasks have been placed in the "Tower Playbooks" folder just to keep this place nice and tidy 😄 In this playbook, we need to ensure there 3 are within it to successfully run:
1. hosts
2. become (similar to sudo, gives us admin privileges)
3. roles (the tasks themselves)
Here is a copy of "create_user.yml" playbook:
```yml
---
- hosts: all
  connection: local
  roles:
    - {role: Create_User}
```
Notice we have not named it 'main.yml', this allows us to create specific tasks with multiple roles