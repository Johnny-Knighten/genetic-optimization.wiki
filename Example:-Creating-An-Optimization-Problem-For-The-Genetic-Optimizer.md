This is an example of creating an optimization problem that will be used by the genetic optimization framework. There are two main steps: creating a representation of individuals and creating an object that implements IGenOptimizeProblem. 

## The Example Problem

For this example we will use the problem of optimizing a function. To make this problem more constrained, we will focus on functions with a single independent variable and a single variable ie(the mapping from R -> R). Some example of these types of functions are: f(x)= x^2, f(x)=log(1/x), f(x)=x^4. These function are often referred to as a real valued function with a single variable. To make the problem even more constrained we will only focus on minimization and we will only search for solutions over a range.

## Step 1: Representing An Individual

An individual represents one member of the population used in the genetic optimization problem. Individual's have genes and these genes determine the fitness of the individual. In simpler terms each individual contains a guess at the solution of the problem. The individual contains gene's which are the guesses themselves and dictate how "fit" the individual is.

For our example problem, our guesses are just a single value of x. Given a value of x we can plug it into the desired function and get its output(its "fitness"). Our goal is the minimization of outputs. So the class that represents the individual needs to store a single value that represents a x value. 

If the class that represents an individual is simple you can just use the provided Individual class; however, if the individual is more complicated than just storing simple values you may want to extend Individual. Even if your data is simple it may still be beneficial to extend Individual in order to gain a constructor and to override methods such as toString().

Here is the individual class for the example problem.
```java
public class OneVarFunctionIndividual extends Individual<Double>{

    public OneVarFunctionIndividual(double xValue) {
        this.setGenes(xValue);
    }

    @Override
    public String toString() {
        return Double.toString(this.getGenes());
    }
}
```

## Step 2.1 - Create Boilerplate For Problem Class

First, we will create the class that represents the optimization problem. You simply need to create a class that implements the IGenOptimizeProblem interface.

Here is the boilerplate for this problem:
```java
public class MinimizeOneVarFunction implements IGenOptimizeProblem<OneVarFunctionIndividual> {

    @Override
    public List<OneVarFunctionIndividual> generateInitialPopulation(int populationSize) {
        return null;
    }

    @Override
    public void calculateFitness(List<OneVarFunctionIndividual> population) {

    }

    @Override
    public OneVarFunctionIndividual getBestIndividual(List<OneVarFunctionIndividual> population) {
        return null;
    }

    @Override
    public List<OneVarFunctionIndividual> selection(List<OneVarFunctionIndividual> population, double selectionPercent) {
        return null;
    }

    @Override
    public List<OneVarFunctionIndividual> crossover(List<OneVarFunctionIndividual> subPopulation, int populationSize) {
        return null;
    }

    @Override
    public void mutate(List<OneVarFunctionIndividual> population, double mutationProb) {

    }
}

```

## Step 2.2 - Create A Constructor



Every problem is going to need three pieces of information: the function to minimize, the beginning of the search range, and the end of the search range. Each of these items will be given to the constructor. 

Since this framework utilizes Java 8 we can take advantage of lambdas to represent the function being minimized. In order to do this, we first need to create a functional interface.
```java
@FunctionalInterface
public interface IOneVariableFunction {
    public double getFuncValue(double xValue);
}
```

We can now create the constructor.

```java
private double minDomain;
private double maxDomain;
private IOneVariableFunction function;
private Random random;

public MinimizeOneVarFunction(double minDomain, double maxDomain, IOneVariableFunction function, Random random) {
    this.minDomain = minDomain;
    this.maxDomain = maxDomain;
    this.function = function;
    this.random = random;
}
```

Note: minDomain and maxDomain are the smallest and largest number in the search range.


## Step 2.3 - Generate An Initial Population

To start the optimization algorithm we need to generate a set of random data as a starting point. So we simply create a list of OneVarFunctionIndividuals with random genes(x values).

```java
@Override
public List<OneVarFunctionIndividual> generateInitialPopulation(int populationSize) {
    return this.random.doubles(populationSize, minDomain, maxDomain)
            .mapToObj(OneVarFunctionIndividual::new)
            .collect(Collectors.toList());
}

```


## Step 2.4 - Calculate Fitness

For each individual we need to calculate its fitness and assign this fitness to the individual. In this problem we simply take an individuals genes(x value) and plug it into the function being optimized. Then we assign the functions output as the individuals fitness. For this problem we are going to sort the population by fitness after assigning all individuals their fitness value; this will make selection() and getBestIndividual() a bit easier to implement.

```java
@Override
public void calculateFitness(List<OneVarFunctionIndividual> population) {
    population.stream().forEach(individual -> individual.setFitness(function.getFuncValue(individual.getGenes())));
    Collections.sort(population);
}
```

## Step 2.5 - Get Best Individual

The population was just sorted in ascending order and we are performing minimization, so just grab first element in population. If we did not sort the population in the previous step we would have just performed as linear search to find the min.

```java
@Override
public OneVarFunctionIndividual getBestIndividual(List<OneVarFunctionIndividual> population) {
    return population.get(0);
}
```

## Step 2.6 - Perform Selection Of Top Individuals

Since the population is sorted we will remove a set percentage of the population from the back of the list  of individuals. If we did not sort the population in calculateFitness(), we would have used a priority queue to find the set of individuals with the smallest fitness.

```java
@Override
public List<OneVarFunctionIndividual> selection(List<OneVarFunctionIndividual> population, double selectionPercent) {
    int amountToRemove = (int) Math.floor((1-selectionPercent) * population.size());

    return IntStream.rangeClosed(0, population.size()-amountToRemove-1)
            .mapToObj(population::get)
            .collect(Collectors.toList());
}
```


## Step 2.7 - Cross The Selected Individuals

First we grab random genes(x values) from the sub population, specifically we grab twice as many random genes as the desired population size. Then we take pairs of the randomly selected genes and cross the genes by just taking the average of the two x values.

```java
@Override
public List<OneVarFunctionIndividual> crossover(List<OneVarFunctionIndividual> subPopulation, int populationSize) {
    double[] genes= this.random.ints(populationSize*2,0, subPopulation.size())
            .mapToDouble(i -> subPopulation.get(i).getGenes())
            .toArray();

    return IntStream.range(0, populationSize)
            .mapToDouble(i -> (genes[i] + genes[i+populationSize])/2)
            .mapToObj(OneVarFunctionIndividual::new)
            .collect(Collectors.toList());
}
```


## Step 2.8 - Mutate Genes

Finally we will iterate over the populations and give every gene a chance to be mutated. The probability a gene will bed mutated is controlled by mutationProb which is a parameter given to the optimizer. If your gene consists of multiple values(for example a function with two variables), give each value a mutationProb chance to mutate. To clarify: it's not that there is a mutationProb chance for an individual to mutate, it's a mutationProb chance for a single gene to mutate.

```java
@Override
public void mutate(List<OneVarFunctionIndividual> population, double mutationProb) {
    double[] randomMut =  this.random.doubles().toArray();
    double[] randomX = this.random.doubles(population.size(), minDomain, maxDomain).toArray();

    IntStream.range(0, population.size())
        .filter(i -> randomMut[i] < mutationProb)
        .forEach(i -> population.get(i).setGenes(randomX[i]));
}

```

## Step 3 - Use The Class To Perform Minimization

Now we put everything together and perform the minimization.

```java
// Create A Problem Instance For Function - f(x) = x^2
IGenOptimizeProblem problem = new MinimizeOneVarFunction(-10, 10, (x) -> Math.pow(x, 2), new Random());
        
// Create Optimization Parameter Object
GeneticOptimizationParams params = new GeneticOptimizationParams(1000, 5000, .05, .01);

// Create An Optimizer
GeneticOptimization optimizer = new GeneticOptimization(problem, params);

// Perform Optimization
List<Individual> optimizationGeneration = optimizer.optimize();
```

## Gists Of These Files (Links Now Dead After Account Migration)

Here are links to gists of the files created in this write up:
* [MinimizeOneVarFunction.java](https://gist.github.com/JKnighten/8c0804da9a687f4c28532e95bee44c9f)
* [IOneVariableFunction.java](https://gist.github.com/JKnighten/51ee2001e20aa061caaa952c51ba7a0a)
* [OneVarFunctionIndividual.java](https://gist.github.com/JKnighten/c61b14a6ada17f95a61c148906db1abc)

If you have any questions feel free to contact me!



