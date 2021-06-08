# Quick start

**Warning**: Server docker install is not safe to use if exposed to malicious attackers. The database is not password protected so anyone that can connect to your docker will be able to execute code in the docker and see the results of any security tool done previously on this worker.

**Warning 2**: This section name should be easy start, not quick start. The docker is quite slow to build as it will have to install a set of security tool as well as a mongo and sftp server. (6 minutes with a high speed fiber connection)

## All in one docker

### Install docker hosting server+worker

Clone the repo if not already done:

`$ git clone https://github.com/AlgoSecure/Pollenisator`

Go to All in one directory

`$ cd Pollenisator/AllInOne`


Build the AllInOne docker:

`$ docker build -t allinone-pollenisator .`

Choose 1 free port on your localhost for the API.

Run the docker, replace <API_PORT> to whatever you want:

```docker run -p 127.0.0.1:<API_PORT>:5000 -v `pwd`/../:/home/Pollenisator/ -d allinone-pollenisator```


You are good to go =)

### Install and run the client

In another terminal, go to the pollenisator folder and [install the client](https://github.com/Algosecure/Pollenisator/wiki/Install-Client)

Then run it

`$ python3 pollenisator.py`

Connect to the server with:
* Host : 127.0.0.1
* Port : <API_PORT>
* HTTPS : Uncheck
* username : admin
* password : admin

**Note:** replace `<API_PORT>` and with the port exposed in the docker run command,

If it is the first run, accept when a popup asks you to import the default command set.

## Separate dockers

### Install Server

Install the [server (docker mode)](https://github.com/Algosecure/Pollenisator/wiki/Install-Server)

And run it with the following command and replace `<API_PORT>` with any available port on your machine.

`$ docker run -p <API_PORT>:5000 -d pollenisatorserver`

### Install worker

Install the [worker (docker mode)](https://github.com/Algosecure/Pollenisator/wiki/Install-Workers)

Then run it 

`$ docker run ---net=host -v `pwd`/../:/home/Pollenisator/ -ti pollenisator /bin/bash`

Then, run the worker

`$ ./startWorker.sh`
