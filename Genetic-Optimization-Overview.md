Genetic optimization is a algorithm that is inspired by the process of biological evolution. Generally speaking, 
biological evolution is the process in which individuals mate with one another, which leads to the creation of new 
individuals who have a mixture of their parents genes. The individuals that are more likely to mate are
those who have genes that are more beneficial for surviving (the strong live and are able to mate with others that are
strong). Since the strong are more likely to mate, the genes inherited by offspring should have a higher chance of also
being beneficial for surviving. So as generations of individuals go by, the genes that are beneficial will likely be 
passed down to the new generations.

The generic steps of the genetic optimization algorithm are the following:
1. Generate an initial population of individuals
2. Calculate the fitness of the individuals in the population
3. Select the best individuals in the population to be used for "reproduction"
4. Choose pairs of individuals and cross their genes together to create the next generation's individuals
5. Randomly mutate the genes of the newly created individuals
6. Go back to step 2 until stopping condition is met

Now some notes about important aspects of the above steps.

### Fitness
We need some way to measure how beneficial the genes of an individual are. This fitness measure is what is being
 optimized, that is the goal is to the genes that optimize fitness.

### Individual Selection
The best individuals of a population should be used to create the next generation. In this implementation a specified 
percentage of the best individuals are used for the creation of the next generation while the others are not considered.

### Generating New Individuals/Crossing Genes
Individuals should be randomly paired together(individuals can be paired multiple times) and then their genes should be
crossed to make the genes of a new individual. A simple scheme for pairing individuals can be the random selection of
two individuals where all individuals have an equal chance of being selected. A more complicated scheme can make the 
chance of being selected proportional to the individual's fitness scores(individuals with better genes are more likely 
to reproduce). Genes are crossed by selecting a random crossing point in their genes. Everything from the beginning of 
the first individual's genes to the crossing point are used as the first half of the new individual's genes. Then 
everything from the crossing point to the end of the second individual's genes are used as the second half of the new 
individual's genes.


### Mutations
Genes of newly created individuals are mutated to add more diversity to the gene pool. In this implementation
a specified probability is provided which is used to decide if a gene should be mutated.


### Stopping Conditions
There are a few stopping condition that are popular with genetic optimization: when a specified number of generations 
are created, when a specified fitness goal is reached, and when there are minimal changes between generations fitness.
In this implementation the available stopping conditions are: specifying a max number of generations to be created and
specifying a fitness goal. Specifying a fitness goal makes sense when there is a max/min achievable fitness.




