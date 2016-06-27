### Software List & Descriptions
Right now, Schubert has the following third party software installed:
* **NoMachine** - virtual desktop client
* **Matlab** - for doing arithmetic
* **SublimeText** - to speak weird languages to computers
* **Anaconda** - complete python env, with Python 2, 3, & many many packages
* **PsiTurk** - python (2!) & javascript based web-experiment framework
* **MySQL** - standard relational database management system (RDMS)
* **SequelPro** - a MySQL gui -- it's the stack of pancakes icon

### General Configuration Information
* The bashrc on Macs is apparently found in /etc/
* The **bashrc** file (or maybe it's the **bash_profile**) automatically sources **python2**
* PsiTurk server did not run properly on install; It was failing with message:   
```AttributeError: 'Process' object has no attribute 'get_connections'```   
This was solved by downgrading psutil from v4 to v2:   
```pip uninstall psutil   
pip install psutil==2.2.1```

### MySQL Configuration Notes:
* ccnberkeley currently has "superuser" privileges. 
* * Will need to flush privileges and allow database-specific privileges before actually running experiment.
* Anonymous users currently allowed
* Remote root login is allowed
