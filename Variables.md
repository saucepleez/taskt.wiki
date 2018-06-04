# Variables
![Variable Manager](https://i.imgur.com/HICZkQt.png)

The variable manager allows the user to create variables for use with the automation.  The variables can be used at run-time by script commands to store data.  All script commands that call variables should wrap the variable name within brackets.  When the engine identifies any text within brackets, it validates the containing text against user-defined and system variables.  If a variable match is found, that text is then replaced with the text contained in the variable.

For example, add a Message Box command and define the variable to be displayed (variable name in brackets):

![Message Box Command](https://i.imgur.com/TrhqrzJ.png)

Save and Run:

![Run Result](https://i.imgur.com/ZV7APqc.png)

This functionality is useful when you want to store a result and pass it into another command.  Note there are also system variables generated at run-time which can pick up the current user's name, desktop path, etc.