# Algogo Bukkit
Here is the documentation of Algogo Bukkit. You don't really need to know the [Basics of Algorithms](https://github.com/Skyost/Algogo/wiki/Basics-of-Algorithms).     
This page is mainly taken from the [BukkitDev page](http://dev.bukkit.org/bukkit-plugins/algogo-bukkit/).

## How does it work ?
You create an algorithm with Algogo Desktop (which can be downloaded here), place it in the algorithm folder and run it with /algogo launch [filename]. You can interrupt it with /algogo interrupt.    
Algogo Bukkit is like a console for your algorithms, directly in Minecraft.

A list of commands is available below.

## Commands
Command with arguments | Permission | Description
-----------------------|------------|-------------
/algogo launch [filename] | algogo.launch | Launch an algorithm. 
/algogo interrupt | algogo.interrupt | Interrupt the algorithm. 
/algogo list | algogo.list | List available algorithms. 
/algogo value <value> | algogo.value | Enter a value (if prompted). If you are a player (not the console), you can enter the value in the chat.

## Configuration
Depth 0 | Depth 1 | Depth 2 | Description |
--------|---------|---------|--------------
|config||||
||enable|||
|||updater|Enable [[http://www.skyost.eu/skyupdater.txt|Skyupdater]].|
||algorithms|||
|||folder|The folder where you place your algorithms.|
|||debug|If you want to debug your algorithms.|

## BukkitDev Page
A BukkitDev Page with videos and other informations is available [here](http://dev.bukkit.org/bukkit-plugins/algogo-bukkit/).