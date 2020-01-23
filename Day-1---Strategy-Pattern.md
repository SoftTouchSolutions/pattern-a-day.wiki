

# Introduction

Welcome to another day in the series 23-Days-in-patterns.  In this series a practical project is used to break down 23 core design patterns defined in the gang-of-four book: [Design Patterns, Elements of Reusable software](https://www.amazon.co.uk/Design-patterns-elements-reusable-object-oriented/dp/0201633612/ref=sr_1_1?crid=2GX83VIMD6RBQ&keywords=gang+of+four+design+patterns&qid=1579647874&sprefix=gang+of+ffour%2Caps%2C142&sr=8-1).  We also make use of the Microsoft.NET implementations from which our list above was summarised [here](https://www.dofactory.com/net/design-patterns). We will also use this web resource as a primary reference for this workshop.  Today we consider the strategy pattern.

Did you know that there are 3 ways in which design patterns can be categorised?  They are behavioural, structural and creational.  While creational is related to the way in which objects are instantiated, the other two are more or less entangled into one another but generally imply what their names mean.  In [Day 0](Day-0---Introduction.md), I elaborate on these three groups however, today, the strategy pattern, which is placed into the behavioural category, is the pattern in focus for today's workshop.  Before we dive in, it is worthy of mentioning that we follow the [dofactory.com's](https://dofactory.com/net/design-patterns) style of analysing the patterns we however include a motivation for each pattern.  The presentation of each design pattern therefore takes the following format
1. Definition: This is a brief summary of the design pattern
2. UML Class definition: This is the design specification in language-neutral object oriented terminology using Unifed Modelling Language UML. You can get a primer [here](https://www.uml-diagrams.org/class-reference.html).
3. Participants
4. Intent and Motivation
5. Code structure
6. Applications

## What is the strategy pattern?

The strategy pattern has been defined as encapsulating elements of an algorithm into a class.  Or the encapsulation of a family of algorithms, such that they can be interchangeable and independent from clients that use them.

In addition, we will also apply rapid prototyping and incremental design patterns.  And while these are not formal members of the core design pattern tools we shall consider, we reapply the design pattern methodology to these programming styles such that while we are using an actual product to illustrate design patterns, we begin with a minimum viable product (MVP).  The minimum viable product or MVP, is a prototype of the final product that meets the minimum requirements of the final product.  From the MVP, we continue to incrementally refactor the product taking into consideration various scenarios and refactoring our code with an appropriate design pattern until all the design patterns have been exhausted.

In this workshop we focus on what can be referred to as the 23-core design patterns as defined by the “gang-of-four” in the software design patterns book.  By core, we are simply stating that they are core to object-oriented programming (OOP) and largely identify and attempt to fill in lapses in the object-oriented paradigm (OOP) while at the same time extending core-OOP by attempting to give the overall design a robust structure.

Simply put, the main essence of OOP is code readability and maintainability.  However, without design patterns, OOP can quite quickly get out of hand and again become a nightmare to maintain.  Implementing design patterns helps to add structure and familiarity to OOP code regaining readability and maintainability for the software developer.

That said, please note that asides these 23 “core” patterns, this workshop may in-passing refer to other design patterns not defined in the gang-of-four book.  For instance, the repository pattern. In other words, the term software design pattern is open ended as new patterns are discovered and adopted by the software community in general. 

So let’s dive in.  Here’s the catalogue of 23 design patterns to be considered in this workshop.  These have appropriately been categorised into three groups.  The structural category refers to class, interface and inheritance-oriented patterns. The creational category refers to patterns associated with objects and their instantiation.  Finally, the behavioural category refers to patterns associated with object behavior, event handling and object message passing.

*   Structural
    1. Adapter:  Allow classes having different interfaces interact
    1. Bridge: Separates an object’s interface from its implementation (huh?)
    1. Composite: Allows an objects composition and sub-compositions to be treated uniformly using a tree interface
    1. Decorator: Dynamically adds functionality to objects
    1. Facade:  A single class that represents the interface to an entire subsystem
    1. Flyweight: A fine-grained instance used for efficient sharing (huh?)
    1. Proxy: An object representing another object acting as a pre-processor.    
*   Behavioural
    1. Chain of Resp.  Adds of hierarchy to chain of objects processing requests
    1. Command: Ability to handle commands as objects with an undo utility 
    1. Interpreter: a way to include language elements in a program (huh?)
    1. Iterator: adds the ability to sequentially access elements of a collection
    1. Mediator: Seems to behave like the adapter but at an object level.
    1. Memento: Ability to reflect all object members so as to capture and restore the object’s internal state
    1. Observer: Notifies subscribers of when an object’s state has changed.
    1. State: Ability to fire behaviours based on state change
    1. Strategy: Encapsulates an algorithm in a class
    1. Template: Defines skeleton of an algorithm deferring certain steps to sub-classes
    1. Visitor: Defines new operation without change
*   Creational
    1. Abstract factory: interface for instantiating families of classes 
    1. Builder: separates object construction from the representation
    1. Factory: Defers an objects instantiation to subclasses
    1. Prototype: copy fully initialised objects based on particular object states
    1. Singleton: A class of which only a single instance can exist

Before, we dive into the game we develop along side the design pattern concepts.  This workshop which is based on the works of the gang-of-four book: [Design Patterns, Elements of Reusable software](https://www.amazon.co.uk/Design-patterns-elements-reusable-object-oriented/dp/0201633612/ref=sr_1_1?crid=2GX83VIMD6RBQ&keywords=gang+of+four+design+patterns&qid=1579647874&sprefix=gang+of+ffour%2Caps%2C142&sr=8-1).  We also make use of the Microsoft.NET implementations from which our list above was summarised [here](https://www.dofactory.com/net/design-patterns). We will also use this web resource as a primary reference for this workshop.


# Project structure

The workshop project will follow this format.  As mentioned earlier, an initial MVP is rapidly prototyped and reiterated on.  A [github page](https://github.com/SoftTouchSolutions/pattern-a-day.git) is made available for contributors to fork.  While a track of all implemented patterns is being followed, there will be no particular order of implementation and contributors should feel free to add their thoughts and implementation to any of the design patterns regardless of existing implemented patterns.

Another thing that is worthy of note is that the project will also be implemented in a non-trivial fashion and as such, may have to at a very early stage depend on external and non-core design patterns such as the repository pattern which implements an abstract data storage pipeline.  In addition as we are focusing on using these patterns to solve problems, we shall also use a separation of concerns strategy demonstrated in the model-view-controller (MVC) pattern.  Under the hood, the MVC pattern is an implementation of the strategy pattern.  While we don’t use a full-blown MVC with all the bells and whistles, we shall use the separation of concerns strategy and dependency injection to inject our implemented patterns into our demo application. Another serious challenge facing developers we hope to address during this workshop is that of having UI agnostic framework.  We hope to use the abstract-factory pattern to address this concern.

In order to avoid code duplication please take note of the following git branch structure and branch-naming convention which respectively take into consideration both the pattern and language implementation. Therefore contributors should make contributions into the corresponding branching apart from individual working copy branches users may also freely apply to existing branches. The branch-naming convention is as follows ```<pattern-x>_<language-y>```.  An illustration of the naming convention is given in the figure below.

![alt_text](img/ghmap.png)

# Tic-tac-toe Game Design

Using the incremental game design as well as the separation of concerns, the game used to illustrate various design patterns is tic-tac-toe.  Two different tic-tac-toe games are designed and implemented.  The first is the simulator where the computer plays against itself and verifies that the game logic works.  This can be referred to as the zero-player prototype. The second game will be where a single player can play against the computer. This is the 1-player prototype.

Note that for the zero-player prototype, there will be two-different prototypes.  The first is without user interface as only the game logic is implemented and tested.  Then incrementally, the user interface is added to the game logic.


## Determining scope

A useful tool for software engineers is to determine the exact features of the application they wish to implement and do no further, at least for the current iteration of the product.  According to Einstein, a concept should be made as simple as possible and no simpler.  Accordingly, we make the following game constraints:

1. Although tic-tac-toe is a two player game where one player plays against the other, we shall limit our design to either a zero-player game (where the computer plays against itself) or a one-player game where one player competes against the computer.
2. Next, let us make the user happy by not introducing intelligence into the game play of the computer.  Therefore the computer simply plays the game using random guesses rather than tactical game-play.
3. The player can only be ‘X’ and the computer is always ‘O’ for the 1-player prototype.
4. The game always starts with the computer i.e. ‘O’.

The above two assumptions are not applicable to the zero-player game which does not involve user input.  It is also seen here that moving from the zero-player to 1-player game increases the complexity, therefore the zero-player game is a simpler version of the 1-player game.  We therefore have the following phases of development:

![alt_text](img/phases.PNG "image_tooltip")

1. Phase 1  → 0-player prototype: Computer versus computer no GUI
2. Phase 2 → 1-player prototype: Computer versus human no GUI
3. Phase 3 → 1-player prototype: Computer versus human with GUI

## Game Logic

The game logic is developed using the same incremental approach. This time, we use a top down approach to the incremental design where we start with high level game logic and then drill down into detailed implementations.  

Similar to requirements gathering, we gather the basic facts of the game.  Here are some basic facts about the tic-tac-toe game.


### Game Requirements

1. It is a two-player game
2. A player can be either an ‘X’ or an ‘O’
3. The game has nine spaces used for game play.
4. The nine spaces are arranged according to the illustration below

![alt_text](img/brd00.png "image_tooltip")

5. Each player takes turns to fill the spaces with a corresponding ‘X’ or ‘O’ while in an attempt to win the game by three ‘X-s’ or ‘O-s’ in either vertical, horizontal or diagonal while at the same time blocking the opponent from reaching the same goal.
6. The game ends when someone wins or the spaces are filled.


### Requirements Analysis

From the basic facts we can make the following high level game logic.

```
:initialise game // play the first 'O' randomly on the board
:while unfilled game spaces:
	:next player game play
      :if in win state
          :display: winner
          :break
:loop
      :if not in win state
         :display: game was a draw
:end game
```

### Analysis Details

From the top level game design, we start drilling down into some analysis details.  During this detailed-analysis stage, we are concerned with transforming high-level concepts to low-level data structures and algorithms. The first detail we consider is the requirements gathering point number 4.  If we consider requirements analysis facts, point number 4, there’s a nuanced detail that could easily be missed.  First, we observe that there are nine spaces and it is only when we look at the illustration that we find that the nine spaces follow a certain configuration which is the 3 by 3 two-dimensional grid layout. This nuance tells us that there is a need to convert between one dimensional and two dimensional board states.  The actual data structure and algorithm implemented will depend on the target programming language but in the figure below we depict an array of duplets:


![alt_text](img/brd01.png "image_tooltip")


The next software artifact we derive from the requirements is that for each play the game takes a new configuration which can either be a win state or a lose state.  We therefore define 8 win board states in terms of arrays of triplet board space array indices as follows



1. {0,1,2}
2. {3,4,5}
3. {6,7,8}
4. {0,3,6}
5. {1,4,7}
6. {2,5,8}
7. {0,4,8}
8. {2,4,6}


## Game (Phase 0) Design

From the above analysis, we have enough information to design the implementation of phase 0 of the workshop project.  Here’s what the new algorithm looks like:

![alt_text](img/23-Days0.png "image_tooltip")

Here we see that the game-logic can be implemented in a class with three methods namely: isBoardFilled(), getNextState() and checkState() which we consider a better name to be isWinState(). These are in addition to a static gameLoop() method which represents the game logic.  We now obtain the following class diagram.

![alt_text](img/cdm.png "image_tooltip")

In the above diagram, we have already developed the algorithm for the game loop which we called the game logic.  In the next section we develop the algorithm for the remaining three methods.

## [Dart Implementation](https://dartpad.dartlang.org/a230864f8ddb7895f22a3c5166375bee)

```lang:dart
import 'dart:math';

class TicTacToe {
  final _random = new Random();
  final List winstates = const 
    [
      [0,1,2],
      [3,4,5],
      [6,7,8],
      [0,3,6],
      [1,4,7],
      [2,5,8],
      [0,4,8],
      [2,4,6],
    ];
  List gameState = ['-','-','-','-','-','-','-','-'];
  bool XTurnToPlay=false;

  static void gameLoop(){
    var tictactoe=new TicTacToe();
    tictactoe.getNextState();
    while(!tictactoe.isBoardFilled()){
      if(tictactoe.isWinState()){
        print((tictactoe.XTurnToPlay?'O':'X')+' wins');
        return;
      }
    }
    print('game was a draw');
  }
  void getNextState(){
    int v=_next(0,8);
    while(this.gameState[v]!='-'){
      v=_next(0,8);
    }
    this.gameState[v]=this.XTurnToPlay?'X':'O';
    this.XTurnToPlay=!this.XTurnToPlay;
  }
  bool isWinState(){
    return this.winstates.fold(true, (t, e) 
                               => t || ( e.fold(true,(x,y) 
                                                => x && e[0]==y) ));
  }
  bool isBoardFilled(){
    return !this.gameState.contains('-');
  }
  /**
   * Generates a positive random integer uniformly distributed on the      range
   * from [min], inclusive, to [max], exclusive.
   */
  int _next(int min, int max) => min + _random.nextInt(max - min);

}


void main() {
  TicTacToe.gameLoop();
}
```

