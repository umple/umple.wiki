## Introduction
A page to discuss implementation choices for a graph walking and analysis api, as described here in [issue #395](https://github.com/umple/umple/issues/395).

# Graph

## Public Variables and Functions

### hasNext
> public boolean hasNext()  

Returns true when their are reachable nodes that have not been visited and false otherwise.

### isDepthFirst
> public boolean isDepthFirst()

Returns true when the graph walks using depth first search.

# StateMachineGraph
Functionality to walk through a given StateMachine through an UmpleModel. We walk the states through the transitions, which are already stored in the States, which behave as nodes. Each state inherits from Node giving it the visit method and has the isVisited field.

## Public Variables and Functions

### StateMachineGraph
> public StateMachineGraph(Node startNode, String stateMachineName, boolean isDepthFirst)


* MAYBE CHANGE THIS TO BOOLEAN IS NESTED, WHERE YOU ONLY STAY INSIDE THE START NODE'S NAME *
Creates a new Graph to represent a nested state machine.
*startNode* is the state from which the method from which the walking begins. 
*stateMachineName* the name of the nested state machine that will be walked
*isDepthFirst* true when depth first search is used to walk, false for breadth first search.

> public StateMachineLevelGraph(Node startNode, String stateMachineName, boolean isDepthFirst)

### nextNode()
> public Node walk( Graph g, Node source) <br />

A walk through the graph g, starting from source node. For now, it will be assumed to use dfs. Either with method overloading, lambda expressions, or perhaps wrapping with an interface, the user will be able to define how the walk behaves.

It is also possible that the walk will depend on the type of graph it is called from -- i.e. a state machine may default to walking on a flattened interpretation, and have a separate call for walking inside of a given level.

***

### Path Existence
TODO  
***

### Unreachable elements
TODO  
***

### Cyclomatic Complexity
TODO  
***  

### Get Neighbours  
TODO  
***


### Strongly Connected Components
TODO  
***

## Reference APIs
http://clojure.github.io/algo.graph/