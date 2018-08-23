# Tips and Useful Commands
This section contains a collection of general tips and useful commands.

## Find and Kill all instances of Wing Commander
The following terminal command will locate all running instances of Wing Commander (`pgrep wcbot`) on the local system and terminate (`kill`) them.
```sh
pgrep wcbot | xargs kill
```