* Graph_Algo implements the interface graph_algorithms



### The class is dealing with complicated algorithms like: TSP, shortest path, is connected. 
1. What is TSP?
A Graph is called weighted graph when it has weighted edges which means there are some cost associated with each edge in graph.

2. What is directed Graph?
A graph that is made up of a set of vertices connected by edges, where the edges have a direction associated with them.


For more information about our data stracture, you can click the links below:
 
[Directed graph](https://en.wikipedia.org/wiki/Directed_graph)

[Weighted  graph](http://www.mathcs.emory.edu/~cheung/Courses/171/Syllabus/11-Graph/weighted.html)

## Graph_Algo functions
1) **init(graph g)** - Init this set of algorithms on the parameter - graph.

2) **graph copy()** - Compute a deep copy of this graph.

3) **init(String file_name)** - The method saves the graph to a file.


4) **save(String file_name)** - he method saves the graph to a file.

5) **isConnected()** - Returns true if and only if there is a valid path from EVREY node to each other node.  

6) **shortestPathDist(int src, int dest)** - returns the length of the shortest path between src to dest.

7) **List<node_data> shortestPath(int src, int dest)** - returns the the shortest path between src to dest - as an ordered List of nodes.

8) **List<node_data> TSP(List<Integer> targets)** - computes a relatively short path which visit each node in the targets List.

