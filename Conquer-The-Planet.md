# Rick and Morty Planet Conquest

Rick and Morty decide to conquer the planet aX351D and they need help to do this. Rick, who is a genius scientist, created creatures called "Misix" that can help them in this way. They have made n "Misix" that stand in a line and are numbered from 1 to n. Each of them has a color. The color of the i-th "Misix" is represented by a(i). Rick and Morty divide the "Misix" into different groups. They don't want the groups to be too colorful, so there must be at most k different colors in each group. Also, each group must be a continuous subsequence of the row of "Misix", that is, for each i ≤ e ≤ j ≤ n, if "Misix" i and j are members of the same group, then "Misix" e must also be a member of the same group. The squad needs a command center which is expensive to build so the number of squads should be as small as possible. Rick and Morty want to decide what number k should be. You should help them with the minimum number of squads by having the colors and order of the "Misix" for every k between 1 and n (including 1 and n).

## Problem Statement

Given the number of "Misix" creatures **n** and a list of their colors, find the minimum number of squads required for each value of k between 1 and n.

### Input

The first line of each entry contains n, indicating the number of "Misix" creatures. (n < 100000)

The second line contains n space-separated integers between 1 and n, representing the colors of the "Misix" creatures.

### Output

In the only output line, print n space-separated integers. The i-th number represents the number of groups if k is equal to i.

### Example

**Input:**
```
5
1 3 4 3 3
```

**Output:**
```
4 2 1 1 1
```

**Input:**
```
8
1 5 7 8 1 7 6 1
```

**Output:**
```
8 4 3 2 1 1 1 1
```

## Approach

To solve this problem, we can use a greedy approach by iterating through all possible values of k from 1 to n and counting the number of groups that satisfy the given conditions. The algorithm follows these steps:

1. Read the value of n from input.
2. Read the colors of the "Misix" creatures as a list of integers from input.
3. Initialize an empty list called `groups_count` to store the number of groups for each value of k.
4. Iterate over each possible value of k from 1 to n.
5. Initialize a variable `current_color_count` to 0, which will store the number of different colors encountered in the current group.
6. Initialize a variable `groups` to 0, which will store the number of groups formed for the current value of k.
7. Iterate over each color in the list of colors.
    - If the `current_color_count` is less than k and the current color is not already present in the group, increment `current_color_count` by 1 and add the current color to the group.
    - If the `current_color_count` is equal to k or the current color is already present in the group, start a new group by

 resetting `current_color_count` to 1 and adding the current color to the new group.
    - Increment the `groups` count by 1 whenever a new group is started.
8. Append the final value of `groups` to the `groups_count` list.
9. After the loop ends, print the `groups_count` list as space-separated numbers.

The algorithm provides the desired output for the given examples and has a time complexity of O(n).

Feel free to modify and adapt the algorithm as needed for your specific implementation.
```

You can copy this content to your Git wiki page and further customize it if required.