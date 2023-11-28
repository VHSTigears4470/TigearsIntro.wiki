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
* Have it's name as "ToDoClass"
* Initialize an empty string on creation
* Have a function called "add" which takes in a string, and appends it to the ToDo List
* Have a function called "skip" that move the first ToDo Item to the last
* Have a function called "removeTop" that removes the first thing from the ToDo List
* Have a function called "printToDo" that prints all the entire todo list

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

Premise: We'll create two classes: one for the robot's wheels <- we'll call this a subsystem, and another class that uses a subsystem to do something <- we'll call this a command
So the robot's wheel class should have
* The name of the class as "Wheel"
* A constructor that sets the x and y position (they should be ints and an array)
* A getter and setter method for both the x and y variables
* A function called "toString" that prints "(x, y)" for the robot

Meanwhile the command class should have
* The name of the class as "MoveAmount"
* A constructor that takes in a "Wheel" object and two ints, one for how much to move in the x-axis, and another for the y-axis, and stores them in private variables
* A function called "run" that accesses wheel object the class has stored from the constructor, and moves it by the x and y amount passed through the constructor

Here is the driver code:
```
public class Main{
	public static void main(String[] args){
		Wheel robotBase = new Wheel(0, 0);
		MoveAmount moveDiag = new MoveAmount(robotBase, 1, 1);
		MoveAmount moveForward = new MoveAmount(robotBase, 1, 0);
		MoveAmount moveLeft = new MoveAmount(robotBase, 0, -1);
		System.out.println("(" + robotBase.getX() + ", " + robotBase.getY() + ")");
		robotBase.toString();
		moveDiag.run();
		System.out.println("(" + robotBase.getX() + ", " + robotBase.getY() + ")");
		robotBase.toString();
		moveForward.run();
		moveForward.run();
		robotBase.toString();
		moveLeft.run();	
		moveLeft.run();
		robotBase.toString();
	}
}
```

Here is the expected result:
```
(0, 0)
(0, 0)
(1, 1)
(1, 1)
(3, 1)
(3, -1)
```

### Project 3: Dictionary
Premise: Create a dictionary class named "Dictionary" that acts like a personal dictionary
In this class, you will need the following functions:
* A constructor that creates an empty dictionary
  * The dictionary can use be created in anyway. Personally, I would recommend Maps or ArrayLists
  * The dictionary should have String names and definitions
* A constructor that takes in a dictionary class and makes a copy without refrencing the original dictionary (aka change to one dictionary does not affect the other dictionary)
* A function named "add" that takes in a name and a definition and adds it to the dictionary
* A function named "find" that takes in a name and returns a definition. Returns "No Definition Found" if no matching name
* A function named "remove" that takes in a name and removes the name and associated definition
* A function called "getDicitonary" that returns the dictionary itself
* A function called "toString" that returns the entire dictionary as a string, each term and definition on a new line and goes in the format: "term : definition"
* You can use any libraries and create your own methods/functions to get the previous functions done

Here is the driver code:
```
public class Main{
	Dictionary appleDictionary = new Dictionary();
	Dictionary fruitDictionary;
	appleDictionary.add("Green Apples", "They're green :D");
	appleDictionary.add("Grammy Apples", "Hi Grandma!");
	fruitDictionary = new Dictionary(appleDictionary.getDictionary());
	appleDictionary.add("Fuji Apples", "They taste good");
	fruitDictionary.add("Bananas", "Minions");
	fruitDictionary.add("Tomatoes", "Apparently they're fruits");
	fruitDictionary.add("Corn", "Are they a fruit?");
	System.out.println("Apple Dictionary:");
	System.out.println(appleDictionary.toString());
	System.out.println("\nFruit Dictionary:");
	System.out.println(fruitDictionary.toString());
	System.out.print("\nBanana is: ");
	System.out.println(fruitDictionary.get("Banana"));
	System.out.print("\nCorn is: ");
	System.out.println(fruitDictionary.get("Corn"));
	fruitDictionary.remove("Corn");
	System.out.print("\nCorn is: ");
	System.out.println(fruitDictionary.get("Corn"));
}
```

Here are the expected results:
```
Apple Dictionary:
Green Apples : They're green :D
Grammy Apples : Hi Grandma!
Fuji Apples : They taste good

Fruit Dictionary:
Bananas : Minions
Tomatoes : Apparently they're fruits
Corn : Are they a fruit?

Banana is: Minions

Corn is: Are they a fruit?

Corn is: No Definition Found
```

## Aftermath
Wow congrats, you finished everything! You should now be prepared to code in java for our robot. But don't worry, we won't just throw you in without any guidance, head over to the page about FRC to continue your journey. Good luck and best of programming!