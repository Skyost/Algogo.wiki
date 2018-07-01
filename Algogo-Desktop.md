Here is the documentation of Algogo Desktop. You need to know the [Basics of algorithms](https://github.com/Skyost/Algogo/wiki/Basics-of-Algorithms) before continuing further.

**Note :** If you want a list of all available operators, functions and variables, please click [here](https://github.com/Skyost/Algogo/wiki#expression-evaluation).

## GUI
Here is the software's GUI :

![Algogo Desktop GUI](https://github.com/Skyost/Algogo/blob/master/docs/assets/img/wiki/algogo-desktop/gui.png)

Color      | Description
-----------|----------------------------------------------------------------------------------------------------
**RED**    | The _menu bar_, you can open, save, edit title and author of an algorithm, ...
**YELLOW** | The _algorithm tree_, you can visualize the current algorithm.
**GREEN**  | The _title_, you can see the algorithm's title, author and whether it has changed since the last save (with the little start).
**BLUE**   | The _sidebar_, you can edit the lines or test your algorithm.

## Console
Here is the Algogo Desktop console :

![Console](https://github.com/Skyost/Algogo/blob/master/docs/assets/img/wiki/algogo-desktop/console.png)

* The button **Run** allows you to interpret the algorithm.
* If you tick the checkbox, the console will automatically scroll down to the last character.
* The **Save output...** button allows you to save the output in a [HTML file](https://github.com/Skyost/Algogo/blob/master/docs/assets/img/wiki/algogo-desktop/html-export.png).

## Open or save an algorithm
In the menu bar, click on _File_ and here you can open or save an algorithm. One format is currently available : **agg2** (the previous ones, **agg** and **aggc** are deprecated).

## Export your algorithm
**Disclaimer** : This is a _Beta_ feature : there are still remaining some bugs ! Feel free to contribute [here](https://github.com/Skyost/Algogo/tree/master/core/src/main/java/xyz/algogo/core/language/).

Algogo Desktop now allows you to export your algorithm. You just have to go in _File_ → _Export..._ and select the language in which you want to export.

## Using functions
Algogo is using Algogo Core to evaluate mathematical and boolean expressions. To get a list of available operators, constants and functions, please go [here](https://github.com/Skyost/Algogo/wiki#expression-evaluation). You can enter it when you assign a value to a variable or when the user is prompted to enter the value of a variable.

![The console](https://github.com/Skyost/Algogo/blob/master/docs/assets/img/wiki/algogo-desktop/functions-0.png)
![The console](https://github.com/Skyost/Algogo/blob/master/docs/assets/img/wiki/algogo-desktop/functions-1.png)

As of Algogo Desktop **v0.2.2**, a function picker is available. Click on this button ![Function Picker Button](https://github.com/Skyost/Algogo/blob/master/docs/assets/img/wiki/algogo-desktop/function-picker-button.png) to display it (available on text fields where you are allowed to enter mathematical expressions) :

![Function Picker Button](https://github.com/Skyost/Algogo/blob/master/docs/assets/img/wiki/algogo-desktop/function-picker.png)

## Free edition of algorithms

It is possible to directly edit the code of your algorithms without having to use the algorithm tree. To do that, go to _Edit_ and click on _Free edition_ :

![Free edition](https://github.com/Skyost/Algogo/blob/master/docs/assets/img/wiki/algogo-desktop/free-edition.png)

Be warned ! You must enter valid input if you want to go back to the algorithm tree. Another thing to know is that algorithm credits (title and author) are not supported in free edition.

Double-click on a function and it will be integrated to your current expression.