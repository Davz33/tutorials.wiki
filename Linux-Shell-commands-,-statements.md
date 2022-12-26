# run command with limited number of CPUs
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