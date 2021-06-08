On the server with mongo and sftp server, go to Pollenisator folder:

## Docker Installed

Run your built docker with this command
`$ docker run -p <SFTP_PORT>:22 -p 27017:27017 -d pollenisatorserver`

* SFTP_PORT : Replace SFTP port with a port you can open on your server (22 is default but often already used). 
**DO NOT FORGET** to change config/client.cfg
`sftp_port:<SFTP_PORT>`

## Manually Installed

`$ cd ~/Pollenisator`

Then use this command if ssl is not configured:

`$ ./startServices.sh`

If ssl is configured, use :

`$ ./startServices.sh --ssl`

**DO NOT FORGET** to enable ssl option in the config/client.cfg file
`ssl:True`

You will need the `ca.pem` and `server.pem` on the server and `client.pem` as well as `ca.pem` **on each worker/client**.