This is an example of creating an optimization problem to be used by the genetic optimizer. There are two main steps: creating a representation of individuals and creating an object that implements IGenOptimizeProblem. 

## The Example Problem

For this example we will use the problem of optimizing a function. To make this problem more constrained, we will focus on functions with a single independent variable and a single variable ie(the mapping from R -> R). Some example of this functions are: f(x)= x^2, f(x)=log(1/x), f(x)=x^4. To make the problem even more constrained we will only focus on minimization and we will only search for solutions over a range.

## Step 1: Representing An Individual

An individual represents one member of the population used in the genetic optimization problem. Individual's have genes and these genes determine the fitness of the individual. In simpler terms each individual represents a guess at a solution to the problem. The individual contains gene's which is the values used to guess the solution. We use the genes to generate a solution and score how well that solution is.

For our example problem our guesses are just a single value of x. Given a value of x we can plug it into the desired function and get its output. Our goal is the minimization of outputs. So are class that represents the individual needs to store a single value that represents a x value. 

If the class that represents an individual is simple you can just use the provided Individual class; however, if the individual is more complicated than just storing simple values you may want to extend Individual. Even if your data is simple it may still be beneficial to extend Individual and to gain A constructor and override methods such as toString().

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

## 2.2 - Create A Constructor



Every problem is going to need three pieces of information: the function to minimize, the beginning of the search range, and the end of the search range. Each of these items will be given to the constructor. 

Since this library uses Java 8 we can take advantage of lambdas to represent the function. To take advantage of lambda first we need to create a functional interface.
```java
public interface IOneVariableFunction {
    public double getFuncValue(double xValue);
}
```

We name it IOneVariableFunction because the output is a real value and the input will be a single real value(aka R->R).

Now we can create the constructor.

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


## 2.3 - Generate An Initial Population

```java
@Override
public List<OneVarFunctionIndividual> generateInitialPopulation(int populationSize) {
    return this.random.doubles(populationSize, minDomain, maxDomain)
            .mapToObj(OneVarFunctionIndividual::new)
            .collect(Collectors.toList());
}

```


## 2.4 - Calculate Fitness

```java
@Override
public void calculateFitness(List<OneVarFunctionIndividual> population) {
    population.stream().forEach(individual -> individual.setFitness(function.getFuncValue(individual.getGenes())));
    Collections.sort(population); // Sort Now To Make selection() More Efficient
}
```

## 2.5 - Get Best Individual

Population was just sorted in ascending order and we want to minimize so grab first element in population.

```java
@Override
public OneVarFunctionIndividual getBestIndividual(List<OneVarFunctionIndividual> population) {
    return population.get(0);
}
```

## 2.6 - Perform Selection Of Top Individuals

Since population is sorted we just remove the a set percentage from the back of the population

```java
@Override
public List<OneVarFunctionIndividual> selection(List<OneVarFunctionIndividual> population, double selectionPercent) {
    int amountToRemove = (int) Math.floor((1-selectionPercent) * population.size());

    return IntStream.rangeClosed(0, population.size()-amountToRemove-1)
            .mapToObj(population::get)
            .collect(Collectors.toList());
}
```


## 2.7 - Cross The Selected Individuals

First we grab random genes from the sub population, specifically we grab twice as many random genes as the desired population size. Then we take pairs of the randomly selected genes and cross the genes by just taking the average of the two.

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


## 2.8 - Mutate Genes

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



