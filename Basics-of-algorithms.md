# Basics of algorithms
Algogo allows you to create algorithms. But before everything, we need to know what is an algorithm.

## What is an algorithm ?
In mathematics and computer science, an algorithm is a step-by-step set of operations to be performed.    
For instance, the [Euclid's algorithm](https://en.wikipedia.org/wiki/Euclidean_algorithm) is divided in 9 steps : 

![Euclid's algorithm steps](https://upload.wikimedia.org/wikipedia/commons/d/db/Euclid_flowchart.svg)

We are going to explain those steps :

1. We input two numbers, one is stored in a space called a variable and named _A_. The second number is stored in a variable _B_.
2. Condition : if the variable _B_ is equal to 0 we go to step 8, otherwise we go to the next step.
3. Another condition : if _A_ is greater than _B_, we go to step 6, otherwise we go to the next step.
4. We assign the value _B_ - _A_ to _B_ (this is why it is called a variable, opposite of a constant).
5. We go to step 2.
6. We assign the value _A_ - _B_ to _A_.
7. We go to step 2.
8. We print the value of the variable _A_.
9. End of the algorithm.

## Statements
As we've just seen, an algorithm is a suite of instructions called statements. We are going to explain these instructions. Every snipped here is written in [pseudocode](https://en.wikipedia.org/wiki/Pseudocode) and in "Algogo language" at the end of each description.

### Assignment
This instruction allows you to assign a value to a variable (or a constant) :

	0 → A
	A + 1 → A

The value of the variable _A_ is now **1**. In Algogo :

![A <- 0 A <- A + 1](https://github.com/Skyost/Algogo/blob/gh-pages/assets/img/wiki-images/basics/assignment.png)

### Condition
With this instruction, you can run a specific action only if one (or more) condition is met.

	0 → A
	IF A == 0
		1 → A

Here, we are assigning the value **0** to _A_ and we are testing if this variable is equal to **0**. As it is true, the value of _A_ is now **1**.    
You can run an action if the condition is not satisfied too, with an _ELSE_ block :

	1 → A
	IF A == 0
		A + 1 → A
	ELSE
		0 → A

In this snippet, we are first giving the value **1** to _A_ and testing if this variable is equal to **0**. It is false so we are going to run the code below the _ELSE_. In Algogo :

![A <- 1 IF A == 0 ...](https://github.com/Skyost/Algogo/blob/gh-pages/assets/img/wiki-images/basics/condition.png)

### Input and output (I/O)
You can prompt the user to give a value to a variable :

	INPUT A

The variable _A_ will take the value that the user will want to give.     
Now we are going to combine this with the output instruction :

	INPUT A
	OUTPUT A

The algorithm will output what the user has entered. In Algogo :

![READ_VARIABLE A SHOW_VARIABLE A](https://github.com/Skyost/Algogo/blob/gh-pages/assets/img/wiki-images/basics/io.png)

### Loops
An algorithm can run an action multiple times thanks to something called _loops_. There are two main types of loops :

#### While
This instruction allows you to run a specific action while a condition is met. Example :

	0 → A
	WHILE A < 10
		A + 1 → A
		DISP A

This snippet while run the code below the _WHILE_ 10 times and will display `1 2 3 4 5 6 7 8 9 10`. In Algogo : 

![A <- 0 WHILE A < 10 ...](https://github.com/Skyost/Algogo/blob/gh-pages/assets/img/wiki-images/basics/while.png)

#### For
This loop is used to repeat a section of code known number of times. Sometimes it is the computer that knows how many times, not you, but it is still known. An example :

	FOR A FROM 0 TO 10
		DISP A

This code will run exactly the same action as the previous one. It is your job to choose the most optimized instruction. In Algogo :

![FOR A FROM 0 TO 10 ...](https://github.com/Skyost/Algogo/blob/gh-pages/assets/img/wiki-images/basics/for.png)

## Conclusion
We have seen everything we need to begin in Algogo with a correct level. Take your keyboards !