## Process Stack Model
Every process that is marked as “live” in the process stack will be executed when the “p_exec()” method is called. After this has occurred, the process stack is updated with new values.
The methods required to create a process:

`p_create(CODE_HERE);`
To create a process, we must first add it to an array of data structures (our process stack). However, it is defined as dead (0). 
The ID is assigned based on the current process stack count, incremented by 1. Predicted execution time is defined by the length of the instruction string divided by 0.01. Other fields are filled as relevant. The global variable used to store the number of processes in the process stack is then increased.


`p_exec(ID_HERE);`
To execute a process, we must first set its value to live (1) in the process stack data structure. This is to enable the process stack executioner to allow the process to be executed.

Next, the process executioner method is called, compiling every process marked as live in the process stack.

The process stack is then updated, by using a linear sorting algorithm. Processes are moved up or down in value based on their predicted execution time. 


`p_destroy(ID_HERE);`
Sets the value of the process to dead (0) and all other values of the data structure to 0. The global variable used to store the number of processes in the process stack is then decreased.


## System Clock Module
The system clock module is responsible for handling the timing of processes. This involves freezing and releasing their states so that the compiler can execute them. 
It is important to note that Renovate OS currently only works in single threaded mode, however these methods are designed to eventually facilitate multiple thread operations.


`p_freeze(ID_HERE, time_in_milliseconds, 0);`
Upon calling this method, the process with the defined ID is set as dead. We then call the system clock method that increments a timer. For every execution cycle by the CPU, a local counter is incremented by 0.00013. 

This method sets the value of a process to live after the local counter is equal to the defined timescale. 

The process stack will now be able to execute this process once again.

### Drawbacks
The problem with this is that we can only support a singular, super slow processor if used on real hardware (it’s much easier with virtual machines as you can set their execution cap). This is due to the system clock incrementing every execution cycle; some processors can count from the desired timed in increments of 0.00013 at different speeds. 





