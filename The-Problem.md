# City Ordering Problem

The City Ordering Problem, also known as the Valid City Path Problem, involves finding a valid order for visiting a set of cities, ensuring the existence of a one-directional road between each consecutive pair of cities.

## Problem Statement

Given a country with **n** cities labeled from 1 to **n**, and a matrix representing the roads between the cities, where a value of 1 indicates the presence of a road from city **i** to city **j**, the task is to find a valid order of visiting the cities.

The goal is to generate a permutation of the numbers 1 to **n** that satisfies the condition: for each **i** in the range [1, **n**-1], there must be a road from city **p<sub>i</sub>** to city **p<sub>i+1</sub>**.

If there is no valid path of length **n**, the program should output a corresponding message.

## Algorithm Overview

1. Create an adjacency list representation of the directed graph based on the given matrix.
2. Implement a Depth-First Search (DFS) algorithm to traverse the graph.
3. Initialize a stack to keep track of the order of visited cities.
4. Perform DFS for each unvisited city, marking visited cities and pushing them onto the stack after visiting all neighbors.
5. Generate the city order by popping cities from the stack in reverse order.
6. If the resulting city order contains all **n** cities, output the valid path.
7. If there is no valid path of length **n**, output the corresponding message.

## Time Complexity

The time complexity of the algorithm is **O(n^2)** due to the nested loops used for matrix processing. For a matrix size of 10^3, the algorithm would take approximately 1 second to execute.

## Example

**Input:**
```
Matrix:
0 1 0
0 0 0
1 1 0
```

**Output:**
```
Valid city order:
3
1
2
```

## Conclusion

The City Ordering Problem involves finding a valid order of visiting cities based on the existence of one-directional roads. The algorithm utilizes DFS and provides a solution that satisfies the given condition or indicates the absence of a valid path. With a time complexity of **O(n^2)**, the algorithm can efficiently handle large matrices of size **n**.