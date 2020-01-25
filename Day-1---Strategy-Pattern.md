

# Introduction

Welcome to another day in the series 23-Days-in-patterns.  In this series a practical project is used to break down 23 core design patterns defined in the gang-of-four book: [Design Patterns, Elements of Reusable software](https://www.amazon.co.uk/Design-patterns-elements-reusable-object-oriented/dp/0201633612/ref=sr_1_1?crid=2GX83VIMD6RBQ&keywords=gang+of+four+design+patterns&qid=1579647874&sprefix=gang+of+ffour%2Caps%2C142&sr=8-1).  We also make use of the Microsoft.NET implementations from which our list above was summarised [here](https://www.dofactory.com/net/design-patterns). We will also use this web resource as a primary reference for this workshop.  Today we consider the strategy pattern.

Did you know that there are 3 ways in which design patterns can be categorised?  They are behavioural, structural and creational.  While creational is related to the way in which objects are instantiated, the other two are more or less entangled into one another but generally imply what their names mean.  In [Day 0](Day-0---Introduction.md), I elaborate on these three groups however, today, the strategy pattern, which is placed into the behavioural category, is the pattern in focus for today's workshop.  Before we dive in, it is worthy of mentioning that we follow the [dofactory.com's](https://dofactory.com/net/design-patterns) style of analysing the patterns we however include a motivation for each pattern.  The presentation of each design pattern therefore takes the following format
1. Definition: This is a brief summary of the design pattern
2. UML Class definition: This is the design specification in language-neutral object oriented terminology using Unifed Modelling Language UML. You can get a primer [here](https://www.uml-diagrams.org/class-reference.html).
3. Participants
4. Intent and Motivation
5. Code structure
6. Applications

# What is the strategy pattern?

The strategy pattern has been defined as encapsulating elements of an algorithm into a class.  Or the encapsulation of a family of algorithms, such that they can be interchangeable and independent from clients that use them.


# Strategy Pattern UML
![Strategy Pattern](img/strategy_uml.png)

# Participating Structure

The Strategy patterns includes
1. Strategy is the interface to be implemented by all ConcretStrategy algorithms. 
2. ConcreteStrategy Various concrete algorithms supporting the general interface
3. Context: This object is configured with a ConcreteStrategy object and maintains a reference to a Strategy object.  It
may also define an interface that lets Strategy access its data.

# Tic-tac-toe Intent and Motivation

The strategy pattern, from the definition, helps to separate algorithms from clients that use them. This is a service-oriented architecture and separation of concerns.  Within the SOLID framework the term Single Responsibility Principle (SRP). 

Strategy, however, goes a step further by defining an interface for dependency injection for the family of algorithms separated from their calling classes and in likewise the calling clients may facilitate cohesion by defining a data access interface.

To apply the strategy pattern to our game, make the strategy  to be Game.  The algorithm interface is the game-loop because most if not all games will consist of this process.  This has now succesfully abstracted a family of algorithms (game) and the concrete strategy (TicTacToe).  This algorithm can now be called from a user interface client.

![tictactoe strategy](img/tictactoe_strategy.png)

In the above image, the context class is the UIContext, the GameStrategy is used in the user interface class of a flutter application.

Also note that in the above illustration.  Only one strategy is implemented.  In later patterns, we will be adding to the list of implementing game strategies. However, in we use the above concrete strategy as our default starting concrete strategy of the strategy pattern implementation.

# Tic-tac-toe Strategy Code Structure
Recall from [day zero](Day-0---Introduction.md) our strategy to develop the game of TicTacToe in phases.
![](img/phases.PNG)

We continue this implementation at phase 2 where we implement a UI client for our game strategy.

```lang:dart
abstract class IGameStrategy {
  IGameState gameState;
  IWinState winState
  void gamePlay();
}

class TicTacToeGame implements IGameStrategy {
  @override
  List gameState = ['-','-','-','-','-','-','-','-','-'];
  @override
  List winStates = [[0,1,2],..]

  @override
  void gamePlay() {
    ...;
  }
}
```

The above code structure gives the general implementation for the strategy interface and the concrete strategy class.  In the next section we show how this is put together with the calling client with some slight modifications.

Recall our game alagorithm:
![alt_text](img/23-Days0.png "image_tooltip")

Here we see that the game-logic can be implemented in a class with three methods namely: isBoardFilled(), getNextState() and checkState() which we consider a better name to be isWinState(). These are in addition to a static gameLoop() method which represents the game logic.  We now obtain the following class diagram.

![alt_text](img/cdm.png "image_tooltip")

In the above diagram, we have already developed the algorithm for the game loop which we called the game logic.  In the next section we develop the algorithm for the remaining three methods.


# Tic-tac-toe Application

In the implementation below 


## [Flutter Implementation](https://github.com/SoftTouchSolutions/pattern-a-day/tree/master/dart_flutter/tictactoe)

