# Algogo Desktop
Here is the documentation of Algogo Desktop. You need to know the [Basics of Algorithms](https://github.com/Skyost/Algogo/wiki/Basics-of-Algorithms) before continuing further.

## What is it ?
Algogo Desktop is an algorithm editor and interpreter. Lightweight and easy to use, it is free and open-source.    
It has a lot of features :
* Lightweight.
* Cross-platform.
* Open-source.
* Automatically checks for updates.
* Print your algorithm or save it in your computer.
* Give a title and an author to your algorithm.
* Can be used for learning purposes.
* Export your algorithm to other languages (PHP, JS, ...).
* Many many more !

## GUI
Here is the software GUI :

![Algogo Desktop GUI](https://github.com/Skyost/Algogo/blob/gh-pages/assets/img/wiki-images/algogo-desktop/gui.png)

Color      | Description
-----------|----------------------------------------------------------------------------------------------------
**RED**    | The _menu bar_, you can open, save, edit title and authors of an algorithm, ...
**YELLOW** | The _algorithm tree_, you can visualize the current algorithm.
**GREEN**  | The _title_, you can see the algorithm's title, author and whether it has changed since the last save (with the little *).
**BLUE**   | The _sidebar_, you can alter the lines or test your algorithm.

## The console
Here is the Algogo Desktop console :

![The console](https://github.com/Skyost/Algogo/blob/gh-pages/assets/img/wiki-images/algogo-desktop/console.png)

* The button **Run** allows you to interpret the algorithm.
* If you tick **Debug**, the console will print the line before it is read.
* The **Save output...** button allows you to save the output in a [HTML file](https://github.com/Skyost/Algogo/blob/gh-pages/assets/img/wiki-images/algogo-desktop/html-export.png).

## Open or save an algorithm
In the menu bar, click on _File_ and here you can open or save an algorithm. Two formats are currently available :   
* **agg** : The default format, can be read through Notepad++ or any text editor (it's a [JSON](https://en.wikipedia.org/wiki/JSON) file).
* **aggc** : Basically the same as **agg** but [gziped](https://en.wikipedia.org/wiki/Gzip).

## Export your algorithm
**Disclaimer** : This is a _Beta_ feature : there are still remaining some bugs ! Feel free to contribute [here](https://github.com/Skyost/Algogo/tree/core/src/fr/skyost/algo/core/language).

Algogo Desktop now allows you to export your algorithm. You just have to go in _File_ → _Export..._ and select the language in which you want to export. An example with [this algorithm](http://www.algogo.xyz/assets/files/examples/InfiniteLoop.agg) :    
* To [Java](https://gist.github.com/Skyost/bec7d4704b12b1622849#file-infiniteloop-agg-java).
* To [JavaScript](https://gist.github.com/Skyost/bec7d4704b12b1622849#file-infiniteloop-agg-js).
* To [PHP](https://gist.github.com/Skyost/bec7d4704b12b1622849#file-infiniteloop-agg-php).

## Using functions
Algogo is using Heartbeat to evaluate mathematical and boolean expressions. Therefore, its [functions](https://github.com/Skyost/Heartbeat#supported-functions) (and [operators](https://github.com/Skyost/Heartbeat#supported-operators)) are available. You can enter it when you assign a value to a variable or when the user is prompted to enter a variable for example.

![The console](https://github.com/Skyost/Algogo/blob/gh-pages/assets/img/wiki-images/algogo-desktop/functions-0.png)
![The console](https://github.com/Skyost/Algogo/blob/gh-pages/assets/img/wiki-images/algogo-desktop/functions-1.png)

As of Algogo Desktop **v0.2.2**, a function picker is available. Click on this button ![Function Picker Button](https://github.com/Skyost/Algogo/blob/gh-pages/assets/img/wiki-images/algogo-desktop/function-picker-button.png) to display it (available on text fields where you are allowed to enter mathematical expressions) :

![Function Picker Button](https://github.com/Skyost/Algogo/blob/gh-pages/assets/img/wiki-images/algogo-desktop/function-picker.png)

Double-click on a function and it will be integrated to your current expression (if your current expression is _A + 2_ and you click on _ABS(expression)_, then the expression will be _ABS(A + 2)_).