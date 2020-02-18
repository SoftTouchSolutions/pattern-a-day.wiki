

# Introduction - TO DO

Welcome to day five in the series 23-Days-in-patterns.  In this series, the TicTacToe game is used to break down 23 core design patterns defined in the gang-of-four book: [Design Patterns, Elements of Reusable software](https://www.amazon.co.uk/Design-patterns-elements-reusable-object-oriented/dp/0201633612/ref=sr_1_1?crid=2GX83VIMD6RBQ&keywords=gang+of+four+design+patterns&qid=1579647874&sprefix=gang+of+ffour%2Caps%2C142&sr=8-1).  We also make reference to the [dofactory.com](https://www.dofactory.com/net/design-patterns) implementations from which the designed patterns are summarised.  Today we consider the observer pattern.

# What is the Observer pattern? -TODO

The observer pattern simulates a publisher-subscriber system where multiple subscriber objects register to a publisher object and for each publication by the publisher all subscribers are notified and can therefore perform multiple actions per subscriber.

# Observer Pattern UML

The Observer Pattern in UML looks like this:

![Observer Pattern](img/observer_uml.png)

# Participating Structure - TODO

The participants in this pattern are the Facade and the Subsystem which my involve multiple classes.

# Intent and Tic-tac-toe Motivation - TODO

The purpose of the facade design is to simplify a complex interface.  A simple application of the TicTacToe is seen in some of the code refactoring within the code revision system.  In this revision, the subsystem consists of one class which is the TicTacToe class.  Notice there was a shift from gameLoop() to gamePlay() from day 0 to day 1 of this series.  The gamePlay() which replaced the gameLoop() function is used as a simple interface for the UIClient calling class.  Here rather than using multiple calls to the TicTacToe class which comprise the complex interface, we refactor the code, removing the game logic from the user interface (ui) class by creating the gamePlay() method within the TicTacToe class which makes all the calls and returns the correct data. 

![tictactoe strategy](img/tictactoe_facade.png)

In the above image, We see multiple calls of the TicTacToe class to itself as opposed to multiple calls from the UI class as shown below:

![tictactoe strategy](img/tictactoe_unfacade.png)

We also show the client making only a single call to the Facade rather than getting bogged down with game logic details.

# Tic-tac-toe Observer Code Structure - TODO
The code structure below shows game play making calls to three internal methods within the TicTacToeGame class which is fine in this case.  In other cases there may be calls to several related classes.


```dart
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