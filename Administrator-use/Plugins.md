# Coding a plugin

A plugin is used to perform all actions that are specific to a tool.
Plugin functions are used when:
  * Build a tool view (To add tool related actions)
  * Before running a tool (To autocomplete the command line)
  * After running a tool (To locate the output file and parse it)

The worker calls a plugin according to its tool configuration json file.

To create a new plugin, it is highly recommanded to start from an existing plugin close in terms of functionality rather than starting from nothing.

Refer to the Developer's zone and [code snippetø](https://github.com/Algosecure/Pollenisator/wiki/Code-Snippets) to create objects.

# Mandatory functions (With the nmap plugin as example)

Every plugin has some mandatory steps. Let's have a look at the Nmap plugin to discover them.

1. `Imports` :
```
from core.plugins.plugin import Plugin #:  Every plugin should inherit the Plugin class
from core.Models.Ip import Ip #: If you want to work with ip objects. replace Ip with Wave, Scope, Port, Defect, Tool...
```

2. `Inherit` : `class Nmap(Plugin):`

3. `function getFileOutputArg`:

Every command must create some file storing its results. If possible, use an easy to parse format provided by your tool. If your tool cannot output result as a file but only print it, redirect it to a file using the " > " terminal operator.

Summary : Should return the option in the command line giving the output file path. " -oA " for Nmap.
          " > " if there is no better output provided. Should always be inbetween spaces.
Args: self
Returns: a string containing the option to redirect tool output to a file

4. `function getFileOutputExt`:
Summary : Should return the file extension to append to the generated file path. For nmap it's "" as nmap create a .nmap, .xml and .gnmap file from the file name given with -oA.
Args: self
Returns: a string (desired output file ext)

5. `function getFileOutputPath`:

This function shoud return the output file name from a command line. 
For example in 'nmap -p80,443 -oA myOutputFile 10.0.0.10', this function should return myOutputFile.
You can use the function self.getFileOutputArg() as it is usually followed by the file name.
For example in nmap plugin ,I use `(commandExecuted.split(self.getFileOutputArg())[-1].strip().split(" ")[0])+".nmap"`
Args: self, commandExecuted.
Returns: a string (path to output file)

6. `function checkReturnCode`:
Summary : Should return True if the return code from tool execution is a valid one. False otherwise. For many tools this would be return returncode == 0. Some tools returns an non standard value so you can ignore this step and always return True.
Args: self, returncode.
Returns: a boolean value.

7. `function Parse`:
Summary : Should read any given file without crashing, extract all useful informations to its plugin and return some tool info. 

**Becareful** For example if you expect a json output of ssh_scan, you have to handle the case where the file is not a proper json file and the case where it is a json file but not one built by ssh_scan.
If the file given is not in the expected format, you must return All return values as None.

Args: self, file_opened. file_opened is a file descriptor to an open file.

 Files are opened using io lib, read in utf-8 and errors are ignored.

Returns: a 4-tuple value:
 * notes : a string. The tool object will have this value in its notes field
 * tags : a list of string. The tool object will have this tags as its tags field  
 * lvl : a string. Describe on which lvl of pentest this tools has been used ("wave", "network", "domain", "ip", "port")
 * targets : A dictionary with a Mongo search pipeline as value. Each object found by those pipeline will have this tool attached to them.


## Other plugin fantastic features and where to find them (Potterhead wink)

Some plugin need more features than others:

### Class variable autoDetect (Find it in the Default.py plugin)

This variable default to True in most plugins.
If this variable is set to False, the parsing method will not be called if no plugin was specified for the tool.
In the default plugin it is easy to understand why we need this setting (it matches every tool, so cannot auto-detect).

### Function `completeCommand` (Find it in the TestSSL.py plugin)

Summary: Complete the given command with the tool output file option and filename absolute path.
Args:
 * command : the command line to complete
 * outputDir : the directory where the output file must be generated
 * toolname : the tool name (to be included in the output file name)
Return:
 The command complete with the tool output file option and filename absolute path.

If not overriden, this function put the output file option and file path at the end of the command.
In the TestSSL plugin, this default behaviour does not work because TestSSL requires the last argument to be the target. So the override will attempt to put the option before the target.


### Function `getActions` (Find it in the Dirsearch.py, Nikto.py and whatweb.py plugins)

Summary: Add buttons to the tool view.
Args:
 * toolmodel : the tool model opened in the pollenisator client.
Return:
 A dictionary with buttons text as key and function callback as value.

If not overriden, this function returns no new actions.

