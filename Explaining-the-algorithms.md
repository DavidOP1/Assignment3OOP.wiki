#The algorithms implementation is in the GraphAlgo.py file.

Explaining the GraphAlgorithmsInterface: 

this is the most important interface, in here we implement all of the algroithms which are being used in the graph. this interface will allow you to get the shortest path distance between 2 nodes, and get the routh which it takes to get to the node. We can also check if the current graph is strongly connected, get it's center and do TSP on a given list of citites. This interface will also allow you to load graph data from a JSON file, or if you create a graph your self , you will be able to save this graph into a JSON file as well.
#Explaining the algorithms used in this assignment:

1.Center:
--
since my ShortestPathDist function creates a hashtable which stores the shortest distance between the src node to each node in the graph, we will only take the biggest shortest distance in that list. we do this to every node in a given graph , and then taking the smallest biggest shortest distance out of all them. We created a function called maxDistNode(Node.id) which receives nodes id as an argument, this function is completely identical to ShortestPathDist, the only difference that in here we return the whole list of shortest distances from entered node to each node in the graph.

2.ShortestPathDist:
--
this function returns the shortest path between 2 nodes, in here we used the Dijkstra algorithm. This function creates a list with all the shortest distances from the node to each node in the graph, so we take only the node with the id of dest.(node.id==dest).

3.ShortestPath:
--
Works exactly the same as ShortestPathDist, but we always keep the parent node, so we can track and save the route.

I created 2 of my own functions: assistShortest, which create a lists that stores all of the nodes of the route from end to beginning , then in our secojnd function findPath we reverse this list and return it, and that's the list which ShortestPath returns.

4.isConnected:
--
We initialize a hashtable of visited nodes, saved by keys(ID's) of the node and the values are boolean. We run a DFS on the graph , and if all of the nodes are not visited , then the graph is not strongly connected. then we reset the hashtable of the visited nodes, then we reverse all of the edges of the graph and create a new graph , we run DFS on the newly created graph, and if all of the edges are not visited then the graph is not strongly connected, if both DFS's pass then the graph is strongly connected. For this function I created my own function DFS() which is implemented iteratively.

Problems I had with isConnected is that at the beginning I did DFS recursively , The problem with this that when I ran the 10k node graph I got a stack overflow, th recursion implemntation of DFS used too much memory so I implemented DFS iteratively, which solved the problem.

5.TSP(Travelling salesman problem): 
--
We are given a list of cities which we need to visit, between every 2 pairs of cities , I run the function ShortestPath and since it returnes the shortest route between those 2 cities, I add it to the list which I need to return at the end.