

# Introduction 

Welcome to day three in the series 23-Days-in-patterns.  In this series the TicTacToe game is used to break down 23 core design patterns defined in the gang-of-four book: [Design Patterns, Elements of Reusable software](https://www.amazon.co.uk/Design-patterns-elements-reusable-object-oriented/dp/0201633612/ref=sr_1_1?crid=2GX83VIMD6RBQ&keywords=gang+of+four+design+patterns&qid=1579647874&sprefix=gang+of+ffour%2Caps%2C142&sr=8-1).  We also make use of the [dofactory.com](https://www.dofactory.com/net/design-patterns) implementations from which the designed patterns are summarised.  Today we begin a mini 4-part series in an attempt to complete the phase 3 of the demo TicTacToe game.  This mini series kicks off with the Abstract Factory pattern.

# What is the Abstract Factory pattern?

In today's episode, the Abstract Factory method is used to design a mini User Interface (UI) framework. The Abstract Factory pattern is a software design method used to specify families of related classes.  So for each family the classes are related. They may have slight differences in behaviour from family to family but the rules of engagement as defined in the class interface remains consistent.

# Abstract Factory Pattern UML - TODO
![Tictactoe UI workflow](img/uiworkflow.jpeg)

# Participating Structure

The participants in this pattern are the Facade and the Subsystem which my involve multiple classes.

# Intent and Tic-tac-toe Motivation - TODO

The purpose of the Facade design is to simplify a complex interface.  A simple application of the TicTacToe is seen in some of the code refactoring within the code revision system.  In this revision, the subsystem consists of one class which is the TicTacToe class.  Notice there was a shift from gameLoop() to gamePlay() from day 0 to day 1 of this series.  The gamePlay() which replaced the gameLoop() function is used as a simple interface for the UIClient calling class.  Here rather than using multiple calls to the TicTacToe class which comprise the complex interface, we refactor the code, removing the game logic from the user interface (ui) class by creating the gamePlay() method within the TicTacToe class which makes all the calls and returns the correct data. 

![tictactoe strategy](img/tictactoe_abstract_simple.png)

In the above image, We see multiple calls of the TicTacToe class to itself as opposed to multiple calls from the UI class as shown below:

![tictactoe strategy](img/tictactoe_unfacade.png)

We also show the client making only a single call to the Facade rather than getting bogged down with game logic details.

# Tic-tac-toe Abstract Factory Code Structure - TODO
The code structure below shows game play making calls to three internal methods within the TicTacToeGame class which is fine in this case.  In other cases there may be calls to several related classes.


```lang:dart
 class UIClient {
     ...
    setState(() {
      _tictactoe.gamePlay();
    });
    ...
}

class TicTacToeGame  {
    ...
  @override
  void gamePlay(){
    if(this.isWinState()||this.isBoardFilled())this.reset();
      this.getNextState();
  }
}
```




# Tic-tac-toe Application -TODO

Below is the implementation of the  FlutterTicTacToeUI factory and FlutterTicTacToeBoard classes which respectively implement the abstract ITicTacToeUIFactory and ITicTacToeBoard classes.

```lang:dart


class FlutterTicTacToeUI implements ITicTacToeUIFactory {
  @override
  ITicTacToeBoard getBoard(TicTacToeGame tictactoe){
    return new FlutterTicTacToeBoard(tictactoe);
  }
}


class FlutterTicTacToeBoard implements ITicTacToeBoard{
  TicTacToeGame _tictactoe;
  FlutterTicTacToeBoardSpace _space;

  FlutterTicTacToeBoard(TicTacToeGame tictactoe) { 
    this._tictactoe=tictactoe;
    this._space=this.getBoardSpace(); 
  }

  @override
  ITicTacToeBoardSpace getBoardSpace(){
    return new FlutterTicTacToeBoardSpace(this._tictactoe);
  }

  @override
  Widget render(){
    return Column(
        crossAxisAlignment: CrossAxisAlignment.center,
        mainAxisAlignment: MainAxisAlignment.center,
        children: <Widget>[
            Container(
              child: Center(child: Text('${this._tictactoe.winner}',
                      style: TextStyle(fontSize: 45),
                      textAlign: TextAlign.center,
                    ),)
            ),
            for (var x in [0,1,2])
              Row(
                mainAxisAlignment: MainAxisAlignment.center,
                children: <Widget>[
                  for(var y in [0,1,2])
                    this._space.render(x*3+y)
                ],
              )
          ],
    );

  }
}

```
We also realise the ITicTacToeBoardSpace in flutter using the FlutterTicTacToeBoarSpace class.

```lang:dart


import 'package:flutter/material.dart';
import 'package:tictactoe/TicTacToeGame.dart';

import 'package:tictactoe/design_patterns/abstract_factory/BoardSpace/ITicTacToeBoardSpace.dart';


class FlutterTicTacToeBoardSpace implements ITicTacToeBoardSpace{

  TicTacToeGame _tictactoe;
  FlutterTicTacToeBoardSpace(TicTacToeGame tictactoe) { 
    this._tictactoe=tictactoe; 
  } 


  @override
  Widget render(int idx){
    return Container(
      decoration: BoxDecoration(
        color: Colors.white, 
        border: Border.all(
          color: Colors.black,
          width: 1,
        ),
        borderRadius: BorderRadius.circular(6)
      ),
      margin: const EdgeInsets.all(3),
      width: 50,
      child: Center(child: Text('${_tictactoe.gameState[idx]}',
        style: TextStyle(fontSize: 45),
        textAlign: TextAlign.center,
      ),)
    );

  }
}
```