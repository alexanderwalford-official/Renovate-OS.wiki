```c
/*
    Things To Note:
    - Once a process is created, it does not execute immediately. This must be called using: p_exec(p_id, p_et).
    - Process execution time is calculated based on the length of the input string, each character counting for 0.01 seconds.
    - The process stack is automatically updated when the process is executed.
    - All processes will be executed after execution of an initial process is they are live.
*/
```
### Process Creation

To create a new process, simply type:
```c
p_create("YOUR_CODE_HERE");
```
For example, to call the boot splash screen all you need to do is:
```c
p_create("splash_screen");
```
Or perhaps if you wish to execute the boot sequence:
```c
p_create("init_boot");
```

### Process Execution
```c
p_exec(P_ID);
```

### Destroying Processes
```c
p_destory(P_ID);
```