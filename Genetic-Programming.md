### Genetic Programming

Every evolutionary algorithm requires a few key features in order to operate. These are:

1. A way to evaluate the fitness of an individual

2. Selective pressure on the population of individuals based on said fitness

3. An intelligent way to make new individuals

For this project we evaluated the fitness of an individual based by computing the formula it represents and comparing that to the wet-bulb temperature in our dataset.

We have two functions that force selective pressure in the population. The first is a "love-selection" which compares the fitness of at least two random individuals and returns the most fit to make offspring with another individual via crossover.
The second is a "death-selection" which compares the fitness of at least two random individuals and returns the least fit to bet removed from the population.