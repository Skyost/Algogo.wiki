# Algogo Core
Algogo Core is hearth of Algogo. It allows you to create, debug and even translate your algorithms !

**Disclaimer** : This page is for developpers only. You would not be able to follow if you are not a Java Developper.

## Include it
Feel free to include the [AlgogoCore JAR](https://drone.io/github.com/Skyost/Algogo/files) or the Maven artifact (code [here](https://github.com/Skyost/Algogo/tree/core#developers)).
[![Build Status](https://drone.io/github.com/Skyost/Algogo/status.png)](https://drone.io/github.com/Skyost/Algogo/latest)

## Create an algorithm
First, you have to create an instance of `Algorithm` :

	Algorithm algorithm = new Algorithm("Title", "Author");

It will create an algorithm with the title _Title_ and the author _Author_.    

## Adding instructions
Now that it is created, we have to add some instructions to our algorithm !    
It's simple ! First, create a line :

	AlgoLine line = new AlgoLine(Instruction.CREATE_VARIABLE, "MyVar", "0");

And add it to your algorithm :

	algorithm.getVariable().addChild(line);

It works in the same way for conditions !

	AlgoLine instructions = algorithm.getInstructions();
	AlgoLine iff = new AlgoLine(Instruction.IF, "MyVar == 0", "true");
	iff.addChild(new AlgoLine(Instruction.SHOW_MESSAGE, "MyVar is equal to 0 !"));
	AlgoLine elsee = new AlgoLine(Instruction.ELSE);
	elsee.addChild(new AlgoLine(Instruction.SHOW_MESSAGE, "MyVar is not equal to 0 !"));
	instructions.addChild(iff);
	instructions.addChild(elsee);

Here are the instructions, the arguments, how to add them and what they do :

Instruction | Arguments | What it does | Example
------------|-----------|--------------|---------
CREATE_VARIABLE | **1** : The name.<br>**2** : The type (0 for _String_, 1 for _Number_). | Creates a variable. | `algorithm.getVariable().addChild(new AlgoLine(Instruction.CREATE_VARIABLE, "variable", "1"))`
ASSIGN_VALUE_TO_VARIABLE | **1** : The variable.<br>**2** : The value (can contain functions and variables). | Assigns a value to a variable. | `algorithm.getInstructions().addChild(new AlgoLine(Instruction.ASSIGN_VALUE_TO_VARIABLE, "variable", "10"))`
SHOW_VARIABLE | **1** : The variable. | Prints a variable | `algorithm.getInstructions().addChild(new AlgoLine(Instruction.SHOW_VARIABLE, "variable"))`
READ_VARIABLE | **1** : The variable. | Prompts the user to enter the value for a variable (can contain functions and variables). | `algorithm.getInstructions().addChild(new AlgoLine(Instruction.READ_VARIABLE, "variable"))`
SHOW_MESSAGE | **1** : The message. | Prints a message. | `algorithm.getInstructions().addChild(new AlgoLine(Instruction.SHOW_MESSAGE, "Hi !"))`
IF | **1** : The condition (≈ Java expression).<br>**2**: A boolean (_true_ if there is a _ELSE_, _false_ otherwise). | Creates a condition. | `algorithm.getInstructions().addChild(new AlgoLine(Instruction.SHOW_MESSAGE, "variable == 10", "false"))`
ELSE | No argument ! | Must be preceded by an _IF_ ! | `algorithm.getInstructions().addChild(new AlgoLine(Instruction.ELSE))`
WHILE | **1** : The condition (≈ Java expression). | Runs a specific action while a condition is met. | `algorithm.getInstructions().addChild(new AlgoLine(Instruction.WHILE, "variable == 10"))`
FOR | **1** : The variable.<br>**2** : Initial value.<br>**3** : End value. | Repeats an action known number of times. | `algorithm.getInstructions().addChild(new AlgoLine(Instruction.FOR, "variable", "0", "10"))`

## Listeners
Algogo Core allows its users to listen what is done through listeners. There are two types of listeners :

### Algorithm Options Listeners
You have to implement `AlgorithmOptionsListener`. Two methods are available :
* `titleChanged(algorithm, title, newTitle)` : Called when `algorithm` change its `title` to `newTitle`.
* `authorChanged(algorithm, author, newAuthor)` : Called when `algorithm` change its `author` to `newAuthor`.

If you return _false_, in one of those methods, the changes will be cancelled.

### Algorithm Thread Listeners
You have to implement `AlgorithmThreadListener`. Five methods are available :
* `threadLaunched(runnable)` : Called when an `AlgoRunnable` (see below for documentation) is launched.
* `lineOutputed(runnable, line, lineBreak)` : Called when a `line` is outputed and if it should have a `lineBreak`.
* `actionRequired(runnable, line, value)` : If an action is required from the `line` (which has a `value` in case of `READ_VARIABLE`). You must return something (an user input for example).
* `lineExecuted(runnable, line, lineNumber, before)` : Called when a `line` is or has been executed (check the value of `before`).
* `threadInterrupted(runnable, ex)` : Called when an `AlgoRunnable` is interrupted. There may be an `ex`.

## Run and debug your algorithm
If you want to debug it, you have to implement `AlgorithmThreadListener` (see above). To run it, create an instance of `AlgoRunnable` and call `run()` or `start()` (this one will call `run()` in a new Thread) :

	new AlgoRunnable(algorithm).start();

That's all !

## Translating in other languages
Maybe the easiest thing to do with Algogo Core. There are currently three language class available : `JavaLanguage`, `JavaScriptLanguage` and `PHPLanguage` (but you can create your own by extending `AlgorithmLanguage`). All of these classes are available in `AlgorithmLanguage.DEFAULT_LANGUAGES`.    
All you have to do is to instanciate a class that extends `AlgorithmLanguage` and call `toLanguage(...)` :

	algorithm.toLanguage(new PHPLanguage());

This will return an algorithm translated to _PHP_.

## Serialization and deserialization
Algogo uses JSON and the library [minimal-json](https://github.com/ralfstx/minimal-json) to serialize and deserialize datas. Therefore, you can use `toJSON()` and `fromJSON(...)` :

	String json = algorithm.toJSON();
	Algorithm clone = Algorithm.fromJSON(json);

A possible use of those methods is reading and saving your algorithm to the Hard Disk Drive.

## Save your algorithm
Algogo Core comes with some default file formats (located in `AlgorithmFileFormat.DEFAULT_FORMATS`, you can extend `AlgorithmFileFormat` to create your own). `Algorithm` class has two methods for loading or writing it in a file : `loadFromFile(path or file[, extension])` and `saveToFile(path or fileReference, extension)`    
Here is a possible implementation used to save your algorithm :    

	File file = new File("C:" + File.separator + "test.agg");
	algorithm.saveToFile(new AtomicReference<File>(file), AlgorithmFileFormat.DEFAULT_FORMATS[0]); // Save it in the default .agg format.

And to open it :

	algorithm.loadFromFile(file); // No need to specify the format, because the path ends with the correct extension (.agg).