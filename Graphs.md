# Graph colouring
 - The minimum number of colours required to colour a graph is its *chromatic number*

## Bipartite colouring
- A bipartite graph can be 2-coloured.

### Checking for a bipartite colouring
- Colour the start node, and then run a depth-first or breath-first  traversal, coluring neighbours a different colour than the current node. If find a neighbour that is the same colour as the current node, the graph is not bipartite.