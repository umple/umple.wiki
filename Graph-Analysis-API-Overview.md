## Introduction
A page to discuss implementation choices for a graph walking and analysis api, as described here in [issue #395](https://github.com/umple/umple/issues/395).

## Graph Models

**State Machines** <br />
Nodes: States <br />
Edges: Transitions (accounting for nesting)

**Graphs by Associations** <br />
Nodes: Classes, interfaces <br />
Edges: Associations

**Constraint Expressions (Trees)** <br />
Nodes: Variables <br />
Edges: Operations

## Public Variables and Functions

### Depth First Search
> public void depthFirstSearch( Graph g, Node source ) 

Sets the pre and post order indexes of the graph g, after applying depth first search starting from source .

***

### Breadth First Search
> public void breadthFirstSearch( Graph g, Node source ) 

Sets the distances in graph g, from node source to all connected nodes, in number of edges, through breadth first search.

***

### Path Existence
> public ArrayList<Node> getPathToNode( Node source, Node target )

Returns the shortest path from source node to target node, using breadth first search. If no path exists, return an empty list.

***

### Unreachable elements
> public ArrayList<nodes> getUnreachableElements( Graph g )

Returns an array list the unreachable nodes of g. If all elements are reachable, the list will be empty.

***

### Cyclomatic Complexity
> public int getCyclomaticComplexity( Graph g )

Returns the cyclomatic complexity of the graph g, denoted v(G)
    
    v(G) = e - n + p    
    G=(E,V):
        e = |E|
        n = |V|
        p = No. of Components
    

----NEED CONFIRMATION OF FORMULA----

***

### Get Neighbours
> public ArrayList<Node> getNeighbours( Node source) 

Returns an ArrayList of the nodes adjacent to the source node.
***


### Strongly Connected Components
> public ArrayList<Graph> stronglyConnectedComponents( Graph g )

Returns, as an ArrayList of components, the strongly connected components of g.

***

## Reference APIs
https://clojure.github.io/clojure-contrib/graph-api.html