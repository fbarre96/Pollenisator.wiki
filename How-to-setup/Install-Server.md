**You can skip this step if a server is already installed in your network.**

The server consists of 2 services : Mongo database and SFTP.

# Docker install

Install docker *https://docs.docker.com/install/*

The server docker is not as secured as a manual install:
* No SSL for Mongo connection
* No password for Mongo connection

It is supposed to be used for testing or simple needs.

If you need a long-term install, or more secure, jump to the second section of this page [Manual install](#Manual)

Consider using docker volumes for persistency.

First clone the git repo:

`$ git clone https://github.com/Algosecure/Pollenisator.git`

`$ cd Pollenisator/server`

To build the docker, use this command (**CHANGE** the SSHPASSWORD argument):

`docker build --build-arg SSHPASSWORD=pollenisator123 -t pollenisatorserver . --no-cache`

Run docker, port can be changed to whatever you want, just change the config file of workers and clients

`docker run -p 22:22 -p 27017:27017 -d pollenisatorserver`

for example, run on port 22222

`docker run -p 22222:22 -p 27017:27017 -d pollenisatorserver`

and change config/client.cfg as well as worker/config/client.cfg 

sftp_port:22222

`docker run pollenisatorserver`

On clients and workers, you will have to edit your client.cfg files to use the running server

Finally, copy the `config/clientSample.cfg` configuration file : 

`$ cp config/clientSample.cfg config/client.cfg`

Then, modify the `config/client.cfg` and `worker/config/client.cfg`
```
sftp_password:<SSHPASSWORD> # The password used when building the docker
sftp_port:<DESIRED_SFTP_PORT>
```

# Manual Install

[Install Mongo](https://github.com/Algosecure/Pollenisator/wiki/Install-Mongo)

[Install SFTP](https://github.com/Algosecure/Pollenisator/wiki/Install-SFTP)