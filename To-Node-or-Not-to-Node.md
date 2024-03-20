(lost draft to crash so saving as I go now)

# Node as Container vs Node as Attribute

In our disease ABMs, all agents exist in a place (or node) at any given moment. This node can either be a container, such that each node contains a number of individuals, or a property of an individual. Which approach is "better" remains to be determined.

## Nodes as Containers

In EMOD, the top-level object or container is the Simulation. The Simulation will contain 1 to N nodes. Each node contains 1 to N Individuals (or agents). Individuals can move between nodes (migration). All transmission occurs within a node. Parallelization can then be done by processing nodes separately, within a given timestep.

## Nodes as Properties

In LASER, we have the option of treating nodes as "just another" property of an individual/agent. There are pros and cons of having the the entire population in a single set of vectors. Migration is done as simply updating the node id of agents. Operations which are node-agnostic can be done on the entire population at once. Operations which are node-wise can be done using node masks and for loops.

