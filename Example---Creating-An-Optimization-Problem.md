This is an example of creating an optimization problem to be used by the genetic optimizer. There are two main steps: creating a representation of individuals and creating an object that implements IGenOptimizeProblem. 

## The Example Problem

For this example we will use the problem of optimizing a function. To make this problem more constrained, we will focus on functions with a single independent variable and a single variable ie(the mapping from R -> R). Some example of this functions are: f(x)= x^2, f(x)=log(1/x), f(x)=x^4. To make the problem even more constrained we will only focus on minimization.

## Step 1: Representing An Individual

An individual represents one member of the population used in the genetic optimization problem. Individual's have genes and these genes determine the fitness of the individual. In simpler terms each individual represents a guess at a solution to the problem. The individual contains gene's which is the values used to guess the solution. We use the genes to generate a solution and score how well that solution is.

For our example problem our guesses are just a single value of x. Given a value of x we can plug it into the desired function and get its output. Our goal is the minimization of outputs. So are class that represents the individual needs to store a single value that represents a x value. 

If the class that represents an individual is simple you can just use the provided Individual class; however, if the individual is more complicated than just storing simple values you may want to extend Individual. Even if your data is simple it may still be beneficial to extend Individual and override methods such as toString().

Here is an example of creating an Individual for our problem with x=5.0:
```java
Individual<Double> individual = new Individual<>();
individual.setGenes(5.0);
```

## Step 2.1 - Create Boilerplate For Problem Class

```java
public class OptimizeFuncProblem implements IGenOptimizeProblem<Individual> {

    public static void main(String[] args) {
        Individual<Double> individual = new Individual<>();
        individual.setGenes(5.0);
    }

    @Override
    public List<Individual> generateInitialPopulation(int populationSize) {
        return null;
    }

    @Override
    public void calculateFitness(List<Individual> population) {

    }

    @Override
    public Individual getBestIndividual(List<Individual> population) {
        return null;
    }

    @Override
    public List<Individual> selection(List<Individual> population, double selectionPercent) {
        return null;
    }

    @Override
    public List<Individual> crossover(List<Individual> subPopulation, int populationSize) {
        return null;
    }

    @Override
    public void mutate(List<Individual> population, double mutationProb) {

    }
}

```