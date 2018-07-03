Algogo Core is the heart of Algogo. It allows you to create, debug and even translate your algorithms ! You can also use it to parse and evaluate mathematical expressions.

**Note :** If you want a list of all available operators, functions and variables, please click [here](https://github.com/Skyost/Algogo/wiki#expression-evaluation).

## Include it

Feel free to include it with your favorite dependency management system. Remember that Algogo Core needs at least Java 8 to work ! You have to replace **x.y.z** by the version provided below (without the _v_) :

![JitPack.io](https://jitpack.io/v/eu.skyost/algogo.svg?style=flat-square)

### Gradle

Add the repository :

```gradle
allprojects {
	repositories {
		...
		maven { url 'https://jitpack.io' }
	}
}
```

And add the dependency :

```gradle
dependencies {
	implementation 'eu.skyost.algogo:core:x.y.z'
}
```

### Maven

Add the repository :

```xml
<repositories>
	<repository>
	    <id>jitpack.io</id>
	    <url>https://jitpack.io</url>
	</repository>
</repositories>
```

And add the dependency :

```xml
<dependency>
	<groupId>eu.skyost.algogo</groupId>
	<artifactId>core</artifactId>
	<version>x.y.z</version>
</dependency>
```

## Evalute an expression

It is pretty easy to parse and evaluate a given expression. Let's say we want to get the result of _2 + 2_ :

```java
String expression = "2 + 2";
ExpressionEvaluator evaluator = new ExpressionEvaluator();
System.out.println("Result of " + expression + " : " + evaluator.evaluate(expression).getValue()); // Result of 2 + 2 : 4
```

## Using variables

Okay, now let's use variables :

```java
String expression = "4 * var";
ExpressionEvaluator evaluator = new ExpressionEvaluator();
evaluator.putVariable(new Variable("var", VariableType.NUMBER, new BigDecimal("20")));
System.out.println("Result of " + expression + " : " + evaluator.evaluate(expression).getValue()); // Result of 4 * var : 80
```

## Using functions

It is also possible to use custom functions. Here is an example :

```java
String expression = "EVEN(2)";
ExpressionEvaluator evaluator = new ExpressionEvaluator();
evaluator.putFunction(new Function("EVEN") {

	@Override
	public Atom evaluate(EvaluationContext context, Atom... arguments) {
		if(arguments.length == 0 || !NumberAtom.hasNumberType(arguments[0])) {
			return NumberAtom.ZERO;
		}
		return new BooleanValue(leftNumber.remainder(new BigDecimal("2"), context.getMathContext()).equals(BooleanAtom.TRUE));
	}

});
System.out.println("Is 2 even ? " + (evaluator.evaluate(expression).getValue().equals(BooleanAtom.TRUE) ? "Yes" : "No")); // Is 2 even ? Yes
```

## Creating algorithms
Right, we have seen how to evaluate expressions, now it's time to truely unleash the power of Algogo. Let's start with an example :

```java
Algorithm algorithm = new Algorithm("title", "author");
algorithm.getVariablesBlock().addStatement(new CreateVariableStatement("n", VariableType.NUMBER));
algorithm.getBeginningBlock().addStatement(new AssignStatement("n", Expression.parse("0")));

WhileLoop loop = new WhileLoop(Expression.parse("n < 10"));
loop.addStatements(new PrintVariableStatement("n", "Value of n : ", true), new AssignStatement("n", Expression.parse("n <- n + 1")));

algorithm.getBeginningBlock().addStatement(loop);
algorithm.evaluate(null, (source, message) -> System.out.println(message));
```

As you can see, we have created a little loop that is going to be evaluated while _n < 10_.

## Translating algorithms

Let's take the algorithm we have just created :

```java
Algorithm algorithm = ...
algorithm.toLanguage(new PythonLanguage());

/*
n = 0;
while n < 10:
	print("Value of n : ");
	print(n);
*/
```

## Parsing algorithms

It is possible to parse algorithms in order to evaluate them. We are first going to talk about the Algogo language.

### Algogo language

#### Root blocks

There are three root blocks : `VARIABLES`, `BEGINNING` and `END`. It is simple : in `VARIABLES` you declare all your variables. In `BEGINNING` you put your algorithm execution. `END` represents the end of the algorithm. For example :

```
VARIABLES
	a : NUMBER
BEGINNING
	PRINT_VARIABLE a "Here is the value of a : "
END
```

As you can see, indentation is very important in Algogo.

#### List of simple statements

Here is a list of all one line statements in Algogo :

* `identifier : type` : **Variable declaration**. Identifier must be unique and must start with a letter. Type must be either `NUMBER` or `STRING`.
* `identifier <- value` : **Assignment**.  Value must be a valid expression.
* `PRINT "message"` : **Prints a message**. Append `NLB` at the end if you do not want a line break.
* `PRINT_VARIABLE identifier "message"` : **Prints a variable with a message**. `message` is optional. Append `NLB` at the end if you do not want a line break.
* `PROMPT identifier "message"` : **Prompts the user to enter the value of a variable**. `message` is optional. Append `NLB` at the end if you do not want a line break.
* `// Comment.` : **One-line comment**.
* `/* Comment. */` : **Multi-line comment**.

#### List of block statements

Here is a list of all block statements in Algogo :

* `IF condition THEN` : **IF block**. Condition must be a valid expression.
* `ELSE` : **ELSE block**. Must be added after an `IF` block.
* `WHILE condition DO` : **WHILE block**. Condition must be a valid expression.
* `FOR identifier FROM value TO value DO` : **FOR block**. Values must be valid expressions.

#### Algorithm examples

Here is a little example using what we have seen previously :

```
VARIABLES
	a : NUMBER
BEGINNING
	INPUT a
	PRINT "You have entered " NLB
	IF a == 0 THEN
		PRINT "zero !"
	ELSE
		PRINT "a non-zero value !"
END
```

### Parsing algorithms

It is pretty easy to parse an algorithm :

```java
try {
	Scanner scanner = new Scanner(System.in);
	String algorithm = readFile("my_algorithm.agg2");
	Algorithm algorithm = Algorithm.parse(algorithm);
	algorithm.evaluate((source, arguments) -> scanner.nextLine(), (source, message) -> System.out.println(message));
	scanner.close();
}
catch(ParseException ex) {
	// Handle parse exceptions here.
}
catch(Exception ex) {
	// If any other exception occurs (I/O exception ?).
}
```