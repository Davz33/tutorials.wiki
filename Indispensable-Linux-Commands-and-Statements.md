# General
## Delete the last command in your history
> Why? You might want to keep your `$HISTFILE` clean to swiftly go back and re-run previous commands. By deleting the bad statement you'll have an easier time doing it  
`history -d -2`
  
More generally, to delete the last n statements:  
`history -d -<n+1>`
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
