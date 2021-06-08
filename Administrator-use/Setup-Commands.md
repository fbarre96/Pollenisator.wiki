# Create your own commands

Click on the Commands menu on the left.

Then left click on the "Commands" Object in the Tree view. This will open the create command form.

![command_insert](uploads/59609fe3db6b34d342d68c8bc77ef38a/command_insert.png)

If you do not understand a parameter, move your mouse over the "?" icon to have more informations about it.

The command line option parameters does not take the binary path or name in it to be generic to all workers/client. Thus, after insertion, you have to edit your worker and local tools.d config file (see https://github.com/Algosecure/Pollenisator/wiki/Configuration). Assign the default plugin to it. This plugins does nothing except marking the tool as todo and write the resulting file in the notes of the tool.

# Setup your new command on workers

This step is mandatory to run the command:
[Tools configuration](https://github.com/Algosecure/Pollenisator/wiki/Configuration#tools-configuration-workers-and-optional-for-client)

# Create a more advanced plugin for your new command

Follow https://github.com/Algosecure/Pollenisator/wiki/Plugins


Optionally, insert your command in an existing **command group** or  create one.
