## Introduction
A page to discuss implementation choices for a graph walking and analysis api, as described here in [issue #395](https://github.com/umple/umple/issues/395).

## Use Cases

### Walk through the graph

## Graph Models

**State Machines**   
Nodes: States    
Edges: Transitions 

Functionality for how to walk through levels, or a flattened version of the state machine will be defined.

**Graphs by Associations**   
Nodes: Classes, interfaces  
Edges: Associations, Generalizations

**Constraint Expressions (Trees)**  
Nodes: Variables   
Edges: Operations

NEEDS CLARIFICATION

## Public Variables and Functions

### Walk
> public void walk( Graph g, Node source) <br />
> public void walk( Graph g, Node source, Enum comparison)

A walk through the graph g, starting from source node. For now, it will be assumed to use dfs. Either with method overloading, lambda expressions, or perhaps wrapping with an interface, the user will be able to define how the walk behaves.

It is also possible that the walk will depend on the type of graph it is called from -- i.e. a state machine may default to walking on a flattened interpretation, and have a separate call for walking inside of a given level.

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
http://clojure.github.io/algo.graph/