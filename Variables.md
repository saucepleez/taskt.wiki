# Variables
![Variable Manager](https://i.imgur.com/HICZkQt.png)

The variable manager allows the user to create variables for use with the automation.  The variables can be used at run-time by script commands to store data.  All script commands that call variables should wrap the variable name within brackets.  When the engine identifies any text within brackets, it validates the containing text against user-defined and system variables.  If a variable match is found, that text is then replaced with the text contained in the variable.