# server.cfg

Launch pollenisator once to create the configuration folder with default values:

`$ pollenisator`

Now you can edit the file inside `~/.config/pollenisator/server.cfg`

It has 8 lines in json format.
```
{
   "host":"127.0.0.1",
   "mongo_port":"27017",
   "ssl":"False",
   "user":"",
   "api_port":"5000",
   "https": "False",
   "password":"",
   "knowledge_api_url": ""
}
```

* `host:` The mongo db ip

* `mongo_port:` port on which the mongo database is open (27017 by default)

* `ssl:` Absolute path to the folder containing client.pem and ca.pem or empty if ssl is disabled

* `user:` The mongo user which have the read/write access to your mongo database.

* `password:` The password for the above user

* `api_port:` The port the API will be listening on, default is "5000"

* `https:` enable HTTPS on API **WARNING**:  Not working yet as it uses adhoc ssl certificates and requests module does not handle it.

* `knowledge_api_url` : An URL to an external API to search defects (more details in the knowledge API section of the wiki)

