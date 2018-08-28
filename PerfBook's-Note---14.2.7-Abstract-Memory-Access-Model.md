Consider the abstract model of the system shown in Fig-ure 14.8.  
Each CPU executes a program that generates memory access operations.  
In the abstract CPU, memory operation ordering is very relaxed,  
and a CPU may actually perform the memory operations in any order it likes,  
provided program causality appears to be maintained. Similarly,  
the compiler may also arrange the instructions it emits in any order it likes,  
provided it doesn’t affect the apparent operation of the program. 
  
每個cpu執行程式都會產生相對應的記憶體存取操作.  
對Abstract CPU來說 記憶體操作順序是非常鬆散的 實際上CPU操作記憶體的順序是非常隨意的.  
provided program causality appears to be maintained.  
Compiler也會依造他的喜好排序instructions, 但不影響程式的結果.
***


