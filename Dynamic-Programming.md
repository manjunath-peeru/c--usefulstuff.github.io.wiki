# What is Dynamic Programming?

Dynamic Programming is a programming paradigm that can systematically and efficiently explore all possible solutions to problem. It is capable of solving wide variety of problems that have following two characteristics

* **Overlapping subproblems** - smaller version of the original problem that can be re-used multiple times
* **Optimal substructure** - an optimal solution that can be formed from solutions to the overlapping problems of the original problem

Examples: 

**Fibonacci series** is classic example of dynamic problem. if we want to find nth Fibonacci number F(n), you can break it into smaller subproblems - find F(n-1) and F(n-2) instead. Then, adding solutions to these subproblems together gives the answer to original questions, F(n-1) + F(n-2) = F(n), which means the problem has **Optimal substructure**, since a solution F(n), can be formed from the solutions to the subproblems. These subproblems are also overlapping - for example, we need F(4) to calculate F(5) and F(6).

# Greedy Vs divide-concur Vs DP
* Greedy problem have optimal substructure, but not overlapping subproblems
* Divide and Concur algorithms partition the problem into disjoint subproblems, solve the subproblems recursively and then combine their solution to solve original problems.  
* Dynamic programming applies when the subproblems overlap - i.e, when subproblems share subproblems. A dynamic program each subproblem just once and then saves its answer in a table, there by avoiding the work of recomputing the answer every time it solves each subsubproblems.

We typically apply dynamic problem to optimization problems. Such problems can have many possible solutions. Each solution has a value, and we wish to find a solution with optimal (minimum or maximum) value. 

## Two ways to implement a DP algorithm

* Bottom-up - also known as tabulation
* top-down - also known as memoization

### Bottom-up(Tabulation)

Bottom-up is implemented with iteration and starts at the base cases. For Fibonacci sequences, the base cases are F(0) = 0 and F(1) = 1.   with bottom-up approach, we would use the base cases to calculate F(2) and then use that result to calculate F(3) and so on...

```
// Pseudocode
F = array of length( n +1 )
F[0] = 0
F[1] = 1
for i from 2 to n:
    F[i] = F[i-1] + F[i-2]
```

### Top-Down( Memoization)

Recursion is basic tool. Made efficient with memoization. If we wanted to find F(n), we try to compute this by finding F(n-1) and f(n-2). This defines recursive patter that will continue until we hit base cases, In this case it is F(0) = F(1) = 1.







 
