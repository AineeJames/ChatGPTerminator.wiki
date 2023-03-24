# Commands ❗

Commands allow for some extra functionality withing GPTerminator, besides just chatting.
In order to work with commands, you must understand the simple command structure.

## Command Structure:

Every command has two parts, the `command initiator` and the `command`:

- `command structure` : \<command initiator>\<command>   (ex. !help)
- `command initiator` : defined in the config file (! by default)
- `command` : all commands can be seen by typing <command initiator>help

## Possible commands:

```
Command : description
!quit : quits the program
!help : prints a list of acceptable commands
!regen : generates a new response from the last message
!save : saves the chat history
!ccpy : copies code blocks from the last response
!pconf : prints out the users current config file
!load : loads a previously saved chatlog
!setconf : switches to a new config
!cpyall : copies all raw text from the previous response
!dalle : generates images and provides a link for download
```

## Command Descriptions:

-`quit` : Simply quits the program

-`help` : Prints a list of possible commands

-`regen` : Regenerates the last response

-`save` : Saves a chat log so the saves path set in the config to be later loaded

-`ccpy` : Allows the user to copy code from a given code block in a responses markdown

-`pconf` : Prints out the current configuration 

-`load` : Loads a chat log that has been previously saved

-`setconf` : Select which config to use

-`cpyall` : Copies the raw text from the previous response

-`dalle` : Uses dalle to generate an image, shows a preview and provides a link to download