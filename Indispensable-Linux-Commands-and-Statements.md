# General
## Delete the last command in your history
> Why? You might want to keep your `$HISTFILE` clean to swiftly go back and re-run previous commands. By deleting erroneous statements and typos, you'll have an easier time doing it  
`history -d -2`
  
More generally, to delete the last n statements:  
`history -d -<n+1>`

## Separate HISTORY files for same user
<details>
  <summary>you can have separate hist..</summary>
  
You can have separate history files in Linux by setting the `HISTFILE` environment variable for each terminal session.  
This can be done in your .bashrc file or by using the bash command-line option -H. For example, if you want to set the history file for a session to be in the directory ~/data_related_commands_hist, you can use the command:
</details>

`bash -H -c "export HISTFILE=~/data_related_commands_hist/.bash_history"`  

The history file will be placed in the `~/data_related_commands_hist`, and all commands run in that session will be written to the file. You can also use the `HISTIGNORE `variable to ignore certain commands from being written to the history file.
# Access
## Create new user with sudo privileges (sudoer)
..and set root's home directory as the new user's home directory  
`useradd -d $HOME -g sudo <username>`  

to assign a new home directory to the user:  
`useradd -m [-d <path>] -g sudo <username>`
## Delete user
`userdel <username>`
## List all user groups
`getent groups`
## List all users and their associated privileges
`sudo -l`
## Copy file permissions to another file
`chmod --reference=source target`
## Copy file ownership to another file
`chown --reference=source target`
# Processes
## Run a command in the background
using the ampersand (&)
```
<command> &
```
## Send a running command to the background
First press Ctrl+Z, then  
`bg`   
you can then list all background jobs via  
`jobs`     
## Run command with limited number of CPUs
If you want to run a command on a specific core, you can use the following command:

```
taskset -ac 1 my_command
```

This will run the command "my_command" on core 1. If you want to run the command on multiple cores, you can specify a comma-separated list of cores. For example:

```
taskset -ac 1,2,3 my_command
```

This will run the command on cores 1, 2 and 3.

-c stands for --cpu-limit  
-a tells taskset to apply restrictions to children processed (e.g. forked processes)
