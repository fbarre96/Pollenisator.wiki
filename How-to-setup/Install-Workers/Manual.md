# Manual Install

A worker is supposed to have a set of tools ready to use. Each of this tool may be installed as you want but then you have to complete the tool configuration file located in the *config/tools.d/* directory

First, clone the Pollenisator repo if not done already

`$ git clone https://github.com/Algosecure/Pollenisator.git`

`$ cd Pollenisator`

Then install requirements :

`$ sudo python3 -m pip install -r requirements.txt`

Check if celery is installed by running:

`$ celery --help`

If you get an error, try:

`$ sudo python3 -m pip install celery --upgrade`

# Install tools

Pollenisator come with plugins and commands. If you want to use them, you have to install [those tools](https://github.com/Algosecure/Pollenisator/wiki/Default-tools)