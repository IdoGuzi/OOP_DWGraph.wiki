### Welcome to the OOP_DWGraph and Pokemons game wiki!
# Background

This game is the third exercise at our OOP course at Ariel university and our lecturer is Prof Boaz Ben Menachem.
The goal in the game is to earn as many points as possible while eating Pokemons using smart agents.
Points are made while agents eat as many Pokemons as they can - means as fast as possible.

## Description of the game world and the problem
In fact the arena is a directed weighted graph That is, we must build smart agents who will run on this graph intelligently and collect Pokemons that are worth a lot of points in the shortest ways.

## Our solution
We use several different algorithms to help us solve the problem as detailed below, but among them you can find the Dijkstra algorithm for finding the shortest path between two entities, we use the "value" member and a priority queue to determine the next Pokemon that we want to eat, we use threads for proper management of the game in terms of runtimes when one thread is responsible for general communication with the server and updates, as well as for the graphics and the other moves the agents on the arena.

[Our code package](https://github.com/IdoGuzi/OOP_DWGraph/wiki/Package) 


## To improve the game enter:
[Coders that want to join the party](https://github.com/IdoGuzi/OOP_DWGraph/wiki/How-To-Improve--important-classes-and-features)

## For a detailed explanation download our JAVA DOC and open the index.html file:
[JAVADOC](https://github.com/IdoGuzi/OOP_DWGraph/tree/master/ex3%20java%20doc)

![](https://github.com/IdoGuzi/OOP_DWGraph/blob/master/pictures/pokemons.jpg)

Important Note for TA & programmers users: YOU SHOULD READ OUR FUCTION DOCUMENTATION FOR OPTIMAL UNDERSTANDING
Watch our results here: [results](https://github.com/IdoGuzi/OOP_DWGraph/wiki/TA:-Our-Grades)