# Basics of Algorithms
Algogo allows you to creates algorithms. But after all, you need to know the basics of algorithms.

## What is an algorithm ?
In mathematics and computer science, an algorithm is a step-by-step set of operations to be performed.    
For instance, the [Euclid's algorithm](https://en.wikipedia.org/wiki/Euclidean_algorithm) is divided in 9 steps : 

![Euclid's algorithm steps](https://upload.wikimedia.org/wikipedia/commons/d/db/Euclid_flowchart.svg)

We are going to explain those steps :

1. We input two numbers, one is stored in a space called a variable (it will be explained later) named _A_ and the second in a variable _B_.
2. Condition : if the variable _B_ is equal to 0 we go to step 8, else we go to the next step.
3. Another condition : if _A_ is superior to _B_, we go to step 6, else we go to the next step.
4. We assign the value _B_ - _A_ to _B_ (this is why it is called a variable, the opposite to a constant)
5. We go to step 2.
6. We assign the value _A_ - _B_ to _A_.
7. We go to step 2.
8. We print the value of the variable _A_.
9. End of the algorithm.