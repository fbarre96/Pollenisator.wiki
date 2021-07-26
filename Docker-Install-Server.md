# Quick start

**Warning**: Server docker install will create an administrator with a default login/password ! Once the server + client installation is complete, update it to a secure one.

## Mongo + Pollenisator API docker


Clone the repo if not already done:

`$ git clone https://github.com/AlgoSecure/Pollenisator && cd Pollenisator`

Build the docker:

`$ docker build -t pollenisatorapi .`

Choose the port that the API will listen on.

Run the docker, replace <API_PORT> to whatever you want:

```docker run -p <API_PORT>:5000 -d pollenisatorapi```

You are good to go =)

You can check the API is running by visiting http://127.0.0.1:<API_PORT>/

### Install a client

You will need a client to connect and interact with the API easily:

Install https://github.com/fbarre96/PollenisatorGUI/

And *do not forget to change the admin password* !

