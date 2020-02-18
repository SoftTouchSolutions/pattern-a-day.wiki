

# Introduction 

Welcome to day three in the series 23-Days-in-patterns.  In this series the TicTacToe game is used to break down 23 core design patterns defined in the gang-of-four book: [Design Patterns, Elements of Reusable software](https://www.amazon.co.uk/Design-patterns-elements-reusable-object-oriented/dp/0201633612/ref=sr_1_1?crid=2GX83VIMD6RBQ&keywords=gang+of+four+design+patterns&qid=1579647874&sprefix=gang+of+ffour%2Caps%2C142&sr=8-1).  We also make reference to the [dofactory.com](https://www.dofactory.com/net/design-patterns) implementations where the designed patterns are summarised.  Today we begin a mini 4-part series in an attempt to complete the phase 3 of the demo TicTacToe game.  This mini series kicks off with the Abstract Factory pattern.

# What is the Abstract Factory pattern?

In today's episode, the Abstract Factory method is used to design a mini User Interface (UI) framework. The Abstract Factory pattern is a software design method used to specify families of related classes.  So for each family the resulting classes are related to one another. They may have  differences in behaviours and implementations from family to family but the rules of engagement as defined in the Abstract Factory interface remains the same.

# Abstract Factory Pattern UML 

The Abstract Factory Pattern in UML looks like this:

![Tictactoe UI workflow](img/abstract_factory_uml.png)

# Participating Structure

The Abstract Factory interface specifies the rules of engagement for participating families of classes.  Each Concrete family of classes create objects according the the specification.  The objects themselves are specified from abstractions which may be realised using various adapations. 

This gives rise to the Abstract factory being realised with various concrete factories.  Each concrete factory having abstract products with each abstract product having respective concrete realisations.

# Intent and Tic-tac-toe Motivation 

In today's workshop, we define a UI Abstract Factory for the TicTacToe user interface board.  With this pattern,alternatively called kit pattern, we specify a contract for creating the TicTacToe board interface.

The four part series will involve the specification of the TicTacToe Board, the TicTacToe Board spaces and finally, the game interactions.  In this first part, we focus on two products of the TicTacToe UI Abstract Factory, the Board and board spaces.  The implementation of Abstract Factory is detailed in today's workshop and in Day 4, we elaborate on the Builder pattern's involvement of the first two TicTacTe UI Abstract Factory products.  The workflow for the TicTacToe User Interface (UI), is given in the illustration below.

![tictactoe strategy](img/uiworkflow.PNG)

It was satisfying to see that the TicTacToe game logic can be abstracted and therefore recoded in other languages in a consistent way.  This feature, however, could not be said about the TicTacToe User Interface code. 

The micro UI-Framework designed just for the TicTacToe game shows that using the Abstract Factory pattern one can implement a ‘mini TicTacToe Kit’ in different languages. Here is the Abstract Factory design specification for the mini TicTacToe UI Framework:

![tictactoe strategy](img/tictactoe_abstract_simple.png)

We show TicTacToe UI Factories for Flutter, DotNetCurses and RustCurses, however we can add an arbitrary number of factories using the same principle.  So for example I may decide to implement a DotNetBlazor instead of RustCurses.  So these various implementations represent the families of the TicTacToe UI abstract factory.

# Tic-tac-toe Abstract Factory Code Structure 
There are four products created by the TicTacToe mini UI Abstract Factory.
1. `ITicTacToeBoard`
2. `ITicTacToeBoardSpace`
4. `ITicTacToeUserInput`
4. `ITicTacToeInputAction`

The UML realisation above shows only the first two products, however, at the end of the mini-series, we implement all the products for the complete mini UI Abstract Factory.

We use an Abstract Factory for the Board while superimposing a Builder pattern for the Board Space which we explore in-depth in the next episode. However, we treat the abstract factory aspect of the Board Space product in today's blog.  Just note however that whereas a regular BoardSpace product would have been declared in the Abstract Factory interface, here it is specified as a subclass of the `ITicTacToeBoard` abstract product. We now have the following implementation
1. The UI Abstract Factory:  `ITicTacToeUIFactory`
2. The Flutter concrete factory: `FlutterTicTacToUI`
3. The abstract TicTacToe board interface: `ITicTacToeBoard`
4. The abstract TicTacToe board space interface: `ITicTacToeBoardSpace`
5. The concrete Flutter TicTacToe board: `FlutterTicTacToeBoard` and
6. The concrete Flutter TicTacToe board space: `FlutterTictacToeBoardSpace`

With these realisations, the Abstract Factory pattern begins to emerge and it can be seen just how elegant and simple the design is.  Below are the contract specifications and in the next section we show the realisations.

```dart

abstract class ITicTacToeUIFactory {
  ITicTacToeBoard getBoard(TicTacToeGame tictactoe);
}

abstract class ITicTacToeBoard {
  ITicTacToeBoardSpace getBoardSpace();
  Widget render();
}

abstract class ITicTacToeBoardSpace {
  Widget render(int space);
}

```

The render method contained in the two product contracts represent family-specific realisations.  For the first family (the flutter realisation), they are being realised using flutter-specific widget code.

# Tic-tac-toe Application

Below is the implementation of the  `FlutterTicTacToeUI` factory and `FlutterTicTacToeBoard` classes which respectively implement the abstract `ITicTacToeUIFactory` and `ITicTacToeBoard` classes.

```dart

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
We also realise the `ITicTacToeBoardSpace` in flutter using the FlutterTicTacToeBoarSpace class.  Please observe that these two realisations are reusing of the `TicTacToeGame` engine object we created at the beginning of the series in [Day 0](Day-0---Introduction.md) and [Day 1](Day-1---Strategy-Pattern.md).

```dart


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

In the above implementation we clearly separate the concerns when mapping out our mini UI elements as evidenced in the four products of the mini UI kit. Also we see that we are able to add a little more styling on the game board space without having to violate the "Don't Repeat Yourself" (DRY) principle of coding.  The game now improves by becoming more elegant as shown in the diagram below showing the previous and current revisions of the game output. The previous revision on the left and the current revision on the right.
![UI improvements](img/absf_changes.PNG)

Finally, observe that the code for the user interface in the main dart file is called using a single line of code.

```dart
...
      body: Center(
        // Center is a layout widget. It takes a single child and positions it
        // in the middle of the parent.
        child: FlutterTicTacToeUI().getBoard(_tictactoe).render()
      ),
...

```