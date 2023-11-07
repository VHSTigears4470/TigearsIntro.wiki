# Java Intro
Hello there! 
FRC has two supported language, Java and C++, there is python but it is not official.
Anyways, we use Java since it is the #1 used language in FRC, meaning that there will be lots of support which is good since the FRC community is a really nice place.

## Beginner Videos
For the people who just started java and have not done AP CSA, please watch [this playlist](https://www.youtube.com/playlist?list=PLmpmyPywZ443PFI8YF3ZMmoEcRfxXckdH) to about video 47, which is about casting an object. A
If you need an editor, try using either use [Replit](https://replit.com/~) (an online coding website) or [BlueJ](https://www.bluej.org/) (a beginner friendly java coding software)

Have you watched the video?
If yes, then congrats, here have cookies 🍪 🍪 🍪 🍪 🍪 🍪 🍪

## Checklist Of Knowledge (✨O - O✨)
By now you should know the following
* Variables (both primitive and objects)
* if - else statements (knowing when and how to use them)
* loops (for loops, while loops, etc)
* lists and traversing them
* reading libraries (ex: try looking at the [Math](https://docs.oracle.com/javase/8/docs/api/java/lang/Math.html) library from java)
* Making methods/functions (overloading) and objects (inheritance and extends)
* "this" and "final" keyword

## Missions!
So what now? 

Well if you want some "fun" coding problems to do you can go [Coding Bat](https://codingbat.com/java) which if you go to AP CSA, you will do so probably login in on a personal account to save yourself some problem.

But its time for some test :D
Actually its more like benchmark mini-projects. These three "tests" are to see how well you can code and debug problems - something that is essential to programming! 
So let's start! 

### Project 1: ToDo List
Premise: Create a ToDo List with [ArrayLists](https://docs.oracle.com/javase/8/docs/api/java/util/ArrayList.html). The main purpose of this project is to read documentation (and search the answer on google cough cough), specifically the Array List class. Overall, the class should 
* initialize an empty string on creation
* When given a string, add it to a ToDo List
* Have a skip function that move the first ToDo Item to the last
* Remove the top thing from the ToDo List
* Prints all the todo list

Here is the driver for This Code
```
public class Main{
	public static void main(String[] args){
		ToDoClass todo = new ToDoClass();
		todo.add(“Eat People /s”);
		todo.add(“Catch Leaves”);
		todo.add(“Run”);
		todo.add(“Buy Groceries”);
		todo.printToDo();
		System.out.println();
		todo.skip();
		todo.skip();
		todo.printToDo();
		System.out.println();
		todo.removeTop();
		todo.printToDo();
	}
}
```
Here is the Expected Results

```
Eat People /s
Catch Leaves
Run
Buy Groceries

Run
Buy Groceries
Eat People /s
Catch Leaves

Buy Groceries
Eat People /s
Catch Leaves
```
### Project 2: Mock Robot

_This isn’t a practical problem but it will be useful down the line for FRC!_
🙂

Premise: Have two classes, one for the robot and another that does makes the robot do something <- we'll call this a command
So the robot class should have
* A constructor that sets the x and y position (they should be ints and an array)
* A getter and setter method for both the x and y variables
* A print statement that prints "(x, y)" for the robot
Meanwhile the command class should
* A constructor that takes the 
### Project 3: Dictionary