# Welcome to the galapagos wiki!

### Description

Galapagos is a distributed Genetic Programming algorithm. Genetic Programming is the process of evolving a set of mathematical formulas to approximate a desired function. Genetic Programming is suitable for a wide variety of domains but for this project we focused on weather data, specifically to approximate a formula for wet-bulb temperature.

### Data Structure(formulas)

Any evolutionary algorithm evolves a set of individuals, in the case of Genetic Programming we evolve a set of formulas. One of the most common approaches is to represent a formula as a tree, with the leafs representing mathematical constants or variables from external data, and nodes to represent binary operations between these leafs. Here is a visual example:

![geneTree](https://upload.wikimedia.org/wikipedia/commons/7/77/Genetic_Program_Tree.png)

Scala has simple and flexible means for creating this type of data structure:

`abstract class Tree`

`case class Node(left: Tree, right: Tree, op: (Double, Double) => Double) extends Tree`

`case class Leaf(x: Double, feature: String) extends Tree`

This works in a very similar way to overloading a class in Java with multiple constructors. Scala can also define functions in terms of multiple cases for a single datatype:

`def printFunction(t: Tree): String = t match {`

`case Node(l, r, op) => printFunction(l) + opToString(op) + printFunction(r)`

`case Leaf(x, f) => x.toString + ":" + f.toString }`

This syntax makes writing recursive functions easier with very concise looking results.

### Genetic Programming

Every evolutionary algorithm requires a few key features in order to operate. These are:

1. A way to evaluate the fitness of an individual

2. Selective pressure on the population of individuals based on said fitness

3. An intelligent way to make new individuals


