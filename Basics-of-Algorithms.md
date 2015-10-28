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

## Instructions
As you have seen previously, an algorithm is a suite of instructions. We are going to see what are those instructions.

### Assignment
This instruction allows you to assign a value to a variable :

	0 → A
	A + 1 → A

The value of the variable _A_ is now **1**.

### Condition
With this instruction, you can run a specific action only if one (or more) condition is met.

	0 → A
	IF A == 0
		1 → A

Here, we are assigning the value **0** to _A_ and we are testing if this variable is equal to **0**. As it is true, the value of _A_ is now **1**.    
You can run an action if the condition is not satisfied too :

	1 → A
	IF A == 0
		A + 1 → A
	ELSE
		0 → A

In this snippet, we are first giving the value **1** to _A_ and testing if this variable is equal to **0**. It is false so we are running the code below the _ELSE_.

### Input and output (I/O)
You can prompt the user to give a value to a variable :

	INPUT A

The variable _A_ will take the value that the user will want to give.     
Now we are going to combine this with the output instruction :

	INPUT A
	OUTPUT A

The algorithm will output what the user has entered.