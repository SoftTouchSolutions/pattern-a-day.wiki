

# Introduction 

Welcome to day six in the series 23-Days-in-patterns.  In this series, the TicTacToe game is used to break down 23 core design patterns defined in the gang-of-four book: [Design Patterns, Elements of Reusable software](https://www.amazon.co.uk/Design-patterns-elements-reusable-object-oriented/dp/0201633612/ref=sr_1_1?crid=2GX83VIMD6RBQ&keywords=gang+of+four+design+patterns&qid=1579647874&sprefix=gang+of+ffour%2Caps%2C142&sr=8-1).  We also refer the [dofactory.com](https://www.dofactory.com/net/design-patterns) implementations from which the designed patterns are summarised.  In this session the mini UI-kit series started on [Day 3](Day-3---Abstract-Factory.md) with the [Abstract Factory pattern](Day-3---Abstract-Factory.md), is concluded in today's workshop with the Observer pattern.

# What is the Observer pattern?

The observer pattern simulates a publisher-subscriber system where multiple subscriber objects register to a publisher object and for each publication by the publisher all subscribers are notified and can, therefore, perform multiple actions per subscriber.

# Observer Pattern UML

The Observer Pattern in UML looks like this:

![Observer Pattern](img/observer_uml.png)

# Participating Structure 

This pattern has two major players, the Subscriber and the Subject.  The Subscriber is also known as the Observer while the Subject can also be referred to as the Publisher.   

Multiple Observers may be attached to a single Subject and listens for changes in the Subject.  Each of the corresponding parties has abstractions and concrete classes.

Each Observer is attached to a corresponding Subject such that when the Subject state changes, the notify method calls the Update method on all attached Observers.

# Intent and Tic-tac-toe Motivation 

In today's workshop, the final phase of the TicTacToe design is implemented where the User Interaction feature is fully functional.

The Abstract UI kit is reused to varying degrees and we have seen the implementation on three different platforms:
The Flutter platform (using dart)
The Microsoft ASP.NET Blazor platform (using C#)
And the NCurses (terminal-based) platform (using C#)
In this session, both Blazor platform User event wire-up and NCurses platform implementation are explored.  

The mini-UI Kit series started with the overall design of the User Interface Abstract Factory.  Recall the UI-kit  workflow below
![input interface](img/uiworkflow.png)

The initial classes for the UI were represented as follows.
![input interface](img/input_tree.png)

The workshop today focuses on the last two tasks of the overall workflow.  That is, on the ActivateUserInput and RespondToUserInput aspects of the mini-UI kit. You may have already guessed how these fall in line with the Observer pattern.  Here the Subject is represented with an `AbstractTicTacToeInputMethod` publisher and the Observer with an `AbstractTicTacToeInputAction` which subscribes to the `AbstractTicTacToeInputMethod`.  

Using the [Factory method](Day-5---Factory-Pattern.md) we again embed two different types of Subscribers and Publishers.  The `AbstractTicTacToeTextInputMethod` publisher, with the corresponding `AbstractTicTacToeTextInputAction` subscriber and the `AbstractTicTacToeMouseInputMethod` publsiher and corresponding `AbstractTicTacToeTextInputMethod`.  The class structure along with the abstractions is in the illustration below.

![User Interface classes](img/input_method.png)

Notice that there are three Concretions for each Abstraction instead of two.  The third concretion represents a generic/default concretion.   Assuming each Factory concretion is a switch case, then the third concretion i.e. `FlutterInputMethod` and `FlutterInputAction` represent the default implementation. The following TicTacToe User interface input Observer design is derived.

![User Input Observer design](img/input_observer.png)

Also, observe that in the initial designs, the Flutter UIKit was used as the concrete classes.  However, in this session, the focus was shifted away from flutter implementation to the NCurses and Blazor platforms.  Thus the observer pattern concretions can be substituted with the various UI-kits as was done having both Blazor and NCurses concretions.  This pattern has been observed in previous sessions within the mini-UI kit series and this is the idea behind the Abstract Factory pattern.  The concept is using a single Abstract Factory abstraction various Kits can be manufactured.  However, let us not deviate from the Observer pattern as this has been covered in [Day 3](Day-3---Abstract-Factory.md).  It is, however, mentioned here as the generative pattern consisting of the Abstract Factory, Factory and Observer patterns are super-imposed within today's session and this explains the degree of complexity in the UML diagram.

An approximation to the overall UI-kit design is shown in the representation below.

![UI Framework](img/ui_framework.png)

This is considered an approximation because, in the figure above, the User Interaction is being used by User Interface components. In the above figure particularly, this is shown to be the `AbstractTicTacToeBoardSpace` whereas in practice it can be any UI component including the Board as well as the BoardSpace components developed in this mini-series.

# Tic-tac-toe Observer Code Structure

To fully implement the Observer pattern, two changes are made to the TicTacToeGame strategy class.

First, the User Interaction logic was added to implement the gameplay between the human and the computer.  Previously implemented simulations were computer versus computer simulations.

```csharp
public class TicTacToeGame:ITicTacToeStrategy {
     ...
        public static void gameLoop() {
            var tictactoe = new TicTacToeGame();
            tictactoe.getNextState();
            while (!tictactoe.isBoardFilled()) {
            tictactoe.getNextState();
            if (tictactoe.isWinState())break;
            }
            if(tictactoe.isWinState())
                Console.WriteLine((tictactoe.XTurnToPlay ? "O" : "X") + " wins");
            else 
                Console.WriteLine("game was a draw");
            tictactoe.printState();
        }
    ...
}
```

![user interaction changes](img/interaction_diff.png)

# Tic-tac-toe Application - TODO

Below is the git diff between the two revisions containing the unfacade and facade changes.

![facade diff](img/facade_diff.png)

We realise just how readable and simplified the facade pattern can make your code when you compare the difference between the facade on the right and unfacade code on the left.