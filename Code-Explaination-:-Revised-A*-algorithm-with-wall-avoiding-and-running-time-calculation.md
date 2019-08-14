# Path planning algorithm(A*) for Indoor autonomous driving
This path planning code is reconstructed for indoor autonomous driving robot based on original A* algorithm.  
Basically, cost calculation in A* algorithm is composed with summation of heuristic cost(h) and goal cost(g).  
However, when use this algorithm directly for robot actuation, the path is generated too close to obstacles.  
Therefore, in this revision, "**Distance Cost**" are added to cost calculation of A* algorithm.  

## Distance cost
According to the distance of current node and nearing obstacle, the distance cost is given.  
In this code, if the obstacle is nearing very next to the current node, this node will have high distance cost.  

## Bug fix from original code
In using

### Original python A* algorithm code is retrieved from 
https://medium.com/@nicholas.w.swift/easy-a-star-pathfinding-7e6689c7f7b2