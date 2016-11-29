### Genetic Programming

Every evolutionary algorithm requires a few key features in order to operate. These are:

1. A way to evaluate the fitness of an individual

2. Selective pressure on the population of individuals based on said fitness

3. An intelligent way to make new individuals

For this project we evaluated the fitness of an individual based by computing the formula it represents and comparing that to the wet-bulb temperature in our dataset.

We have two functions that force selective pressure in the population. The first is a "love-selection" which compares the fitness of at least two random individuals and returns the most fit to make offspring with another individual via crossover.
The second is a "death-selection" which compares the fitness of at least two random individuals and returns the least fit to bet removed from the population.

New individuals are made through crossover, the process of blending traits from two individuals, or mutation, the process of altering traits at random. Interestingly, the first Genetic Programming algorithms did not use mutation at all, viewing it as unnecessary. Later research showed that a small mutation rate can be beneficial which is the approach we took for this project. In our case crossover look at two random subt-rees from two individuals and swaps them. Here is a visual explanation:

![crossover](http://archive.turbulence.org/Works/thacker/Genetic_Prog/cross2.gif)