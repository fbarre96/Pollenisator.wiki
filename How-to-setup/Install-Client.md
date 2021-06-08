# Packets

Add **MongoDB** repo by following this link https://docs.mongodb.com/manual/tutorial/install-mongodb-on-ubuntu/:

Then install these packages:

`$ sudo apt-get install python3-pip git python3-tk python3-pil python3-pil.imagetk xsel mongodb-org-tools`

**Notes** :
* **python3-tk** tkinter should already be installed with python3. But not on all systems.
* **python3-pil** same as tkinter
* **xsel** n'est pas toujours nécessaire si le module pyperclip sait trouver un gestionnaire de presse-papiers seul.
* **mongodb-org-tools** is only required if you want to dump and import pentest database.

# Requirements

If not cloned yet, clone it:

`$ git clone https://github.com/Algosecure/Pollenisator.git`

`$ cd Pollenisator`

Then, install python requirements with pip:

`$ python3 -m pip install -r requirements.txt`