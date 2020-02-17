

# Introduction 

Welcome to day four in the series 23-Days-in-patterns.  In this series the TicTacToe game is used to break down 23 core design patterns defined in the gang-of-four book: [Design Patterns, Elements of Reusable software](https://www.amazon.co.uk/Design-patterns-elements-reusable-object-oriented/dp/0201633612/ref=sr_1_1?crid=2GX83VIMD6RBQ&keywords=gang+of+four+design+patterns&qid=1579647874&sprefix=gang+of+ffour%2Caps%2C142&sr=8-1).  We also make use of the [dofactory.com](https://www.dofactory.com/net/design-patterns) implementations from which the designed patterns are summarised.  In this article, we consider our first generative design pattern. However, our focus will be on the Builder pattern.

# What is the Builder pattern?

In the Builder pattern, The Builder object specifies a part-whole sub-system interface for individual parts making up sub-systems of the whole such that those parts can vary independently at the point creation of the implementing Concrete Builders.

# Builder Pattern UML
![Builder Pattern](img/builder_uml.png)

# Participating Structure

The Abstract Builder specifies the products to be built while the Concrete Builders specifies how each constituting product is built. The Director calls Concrete Builders using the abstract Builder interface.  

# Intent and Tic-tac-toe Motivation

We pick-up right where we left off in [Day 3](Day-3---Abstract-Factory) (Abstract Factory Pattern) where we made slight enhancements to the User Interface by designing a mini UI-Kit.  The complete design looks like this

![tictactoe strategy](img/abstract_tictactoe.png)

A generative pattern was formed by embedding the Builder Pattern within the Abstract Factory Pattern.  The result is that one of the products of the Abstract Factory UI kit we designed for the game of TicTacToe, namely, the ITicTacToeBoard interface is, in fact, an Abstract Builder and as such the  Concrete TicTacToeUI kits constitute the Director that will be calling Concrete Builders via the ITicTacToeBoard abstract Builder.

![tictactoe builder uml](img/tictactoe_abstract_simple.png)

To further illustrate this concept, two Concrete TicTacToeBoard builder classes are implemented. Each of these concrete builders is an ITicTacToeBoard class and gives extra features to our UI kit Abstract Factory implemented [previously](Day-3---Abstract-Factory.md).  Note that because this is a generative design pattern each product of the concrete builder also follows the abstract factory regime and therefore has an abstract template to be followed by each Abstract Factory family.  We now have the design below.
![tictactoe builder](img/tictactoe_builder.png)

The diagram shows how two different TicTacToe boards are created from the ITicTacToeBoard builder. The first FlutterTicTacToeBoard has both FlutterTicTacToeBoardSpace and FlutterTicTacToeBoardLine and the latter, FlutterTicTacToeGWBoard has only FlutterTicTacToeGWBoardSpaces.  The difference between the two is that while the former, FlutterTicTacToeBoard enhances the user interface by using a line to strike-through the winning board spaces, the latter FlutterTicTacToeGWBoard shows the winning spaces by giving them a different set of colours.

# Tic-tac-toe Builder Code Structure - TODO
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


# Tic-tac-toe Application - TODO

Below is the git diff between the two revisions containing the unfacade and facade changes.

![facade diff](img/facade_diff.png)

We realise just how readable and simplified the facade pattern can make your code when you compare the difference between the facade on the right and unfacade code on the left.