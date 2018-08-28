Consider the abstract model of the system shown in Fig-ure 14.8.  
Each CPU executes a program that generates memory access operations.  
In the abstract CPU, memory operation ordering is very relaxed,  
and a CPU may actually perform the memory operations in any order it likes,  
provided program causality appears to be maintained. Similarly,  
the compiler may also arrange the instructions it emits in any order it likes,  
provided it doesn’t affect the apparent operation of the program.
***


