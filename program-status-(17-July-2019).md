Implement: 
1. Add option to include variables for each pair ij of vertices in cnf file, not just 12,... 1n.  
2. Write solutions to cnf files in graph6 format.  
3. Generate equivalent Hadamard matrices which do not diagonalize the same graphs (rows, not columns, right?).  
4. Get all solutions to a cnf formula as efficiently as possible.  
5. Parallelize.  

Optimize: 
1. For each new row type, store the list of **all** associated constraints and apply the simplification heuristic.  
2. Speed up the constraint simplifier.  
3. Improve choices of data types.  

Big problems: 
1. The cnf files are ~12MB (naive cardinality constraints) with ~8k variables or ~3MB (sequential counting) with ~30k variables.  