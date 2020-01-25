

# Introduction

Welcome to another day in the series 23-Days-in-patterns.  In this series a practical project is used to break down 23 core design patterns defined in the gang-of-four book: [Design Patterns, Elements of Reusable software](https://www.amazon.co.uk/Design-patterns-elements-reusable-object-oriented/dp/0201633612/ref=sr_1_1?crid=2GX83VIMD6RBQ&keywords=gang+of+four+design+patterns&qid=1579647874&sprefix=gang+of+ffour%2Caps%2C142&sr=8-1).  We also make use of the Microsoft.NET implementations from which our list above was summarised [here](https://www.dofactory.com/net/design-patterns). We will also use this web resource as a primary reference for this workshop.  Today we consider the strategy pattern.

Did you know that there are 3 ways in which design patterns can be categorised?  They are behavioural, structural and creational.  While creational is related to the way in which objects are instantiated, the other two are more or less entangled into one another but generally imply what their names mean.  In [Day 0](Day-0---Introduction.md), I elaborate on these three groups however, today, the strategy pattern, which is placed into the behavioural category, is the pattern in focus for today's workshop.  Before we dive in, it is worthy to mention that we follow a similar style of analysing the patterns as [dofactory.com](https://dofactory.com/net/design-patterns).  In addition  a motivation for each pattern is included.  The presentation of each design pattern therefore takes the following format
1. Definition: This is a brief summary of the design pattern
2. UML Class definition: This is the design specification in language-neutral object oriented terminology using Unifed Modelling Language UML. You can get a primer [here](https://www.uml-diagrams.org/class-reference.html).
3. Participants: Objects, classes, methods, interfaces involved in making up the pattern
4. Intent and Motivation:  The problem being solved by the design pattern
5. Code structure:  What the design pattern looks like in code
6. Applications: How the code will be applied in our game or otherwise

# What is the strategy pattern?

The strategy pattern has been defined as encapsulating elements of an algorithm into a class.  Or the encapsulation of a family of algorithms, such that they can be interchangeable and independent from clients that use them.


# Strategy Pattern UML
![Strategy Pattern](img/strategy_uml.png)

# Participating Structure

The Strategy patterns includes
1. Strategy is the interface to be implemented by all ConcreteStrategy algorithms. 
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

Recall the game logic:

![alt_text](img/23-Days0.png "image_tooltip")

This logic we called gameLoop() in phase one is now replaced by gamePlay() method which is the interface of the game strategy. In addition to isBoardFilled(), getNextState() and checkState() , in phase 1, we added a private method _next(). In this phase we also add the method reset() and the member winstring.

# Tic-tac-toe Application

The most important modification we make to our TicTacToeGame is that in the implementation we skipped the implemenation of the abstract strategy for the sake of simplification.  Please note however that moving on in future implementations the full implementation of the strategy pattern will be followed.

```lang:flutter
import 'dart:math';

class TicTacToeGame {

  final _random = new Random();
  final List winstates = const [
    [0, 1, 2],
    [3, 4, 5],
    [6, 7, 8],
    [0, 3, 6],
    [1, 4, 7],
    [2, 5, 8],
    [0, 4, 8],
    [2, 4, 6],
  ];
  List gameState = ['-', '-', '-', '-', '-', '-', '-', '-', '-'];
  bool XTurnToPlay = true;
  String winner="";

  static void gameLoop() {
    var tictactoe = new TicTacToe();
    tictactoe.getNextState();
    while (!tictactoe.isBoardFilled()) {
      tictactoe.getNextState();
      if (tictactoe.isWinState())break;
    }
    if(tictactoe.isWinState())
      print((tictactoe.XTurnToPlay ? 'O' : 'X') + ' wins');
    else 
      print('game was a draw');
    tictactoe.printState();
  }
  void reset(){
    this.gameState = ['-', '-', '-', '-', '-', '-', '-', '-', '-'];
    this.XTurnToPlay = true;
    this.winner="";
  }
  void play(){
    if(this.isWinState()||this.isBoardFilled())this.reset();
      this.getNextState();
  }
  void getNextState() {
    int v = _next(0, 9);
    while (this.gameState[v] != '-') {
      v = _next(0, 9);
    }
    this.gameState[v] = this.XTurnToPlay ? 'X' : 'O';
    this.XTurnToPlay = !this.XTurnToPlay;
    this.winner=this.isWinState()?(this.XTurnToPlay?'O':'X')+' wins':(this.isBoardFilled()?'game was a draw':'');
  }

  bool isWinState() {
    return this
        .winstates
        .fold(false, (t, e) 
              => t || (e.fold(true, (x, y) 
                              => x && (this.gameState[e[0]] == this.gameState[y]) && (this.gameState[e[0]]!='-'))));
  }

  bool isBoardFilled() {
    return !this.gameState.contains('-');
  }
  
  void printState(){
    var sb=StringBuffer();
    for(var i=0;i<3;i++){
      for(var j=0;j<3;j++)
        sb.write(this.gameState[i*3+j]);
      print(sb);
      sb.clear();
    }
  }

  /**
   * Generates a positive random integer uniformly distributed on the      range
   * from [min], inclusive, to [max], exclusive.
   */
  int _next(int min, int max) => min + _random.nextInt(max - min);
  void testWinState(){
    for(var i=0;i<this.winstates.length;i++){
      print("${this.winstates[i][0]}=${this.gameState[this.winstates[i][0]]}:${this.gameState[this.winstates[i][0]]!='-'}");
      print("${this.winstates[i][1]}=${this.gameState[this.winstates[i][1]]}:${this.gameState[this.winstates[i][1]]!='-'}");
      print("${this.winstates[i][2]}=${this.gameState[this.winstates[i][2]]}:${this.gameState[this.winstates[i][2]]!='-'}");
    }
  }
}

void main() {

//   var ttt=new TicTacToe();
//   ttt.gameState = ['O', '-', 'X', 'X', 'O', 'X', '-', 'X', 'O'];
//   ttt.printState();
//   print(ttt.isBoardFilled());
//   ttt.getNextState();
//   ttt.printState();
//   print(ttt.isBoardFilled());
//   ttt.getNextState();
//   ttt.printState();
//   print(ttt.isBoardFilled());
 TicTacToe.gameLoop();
}


import 'package:tictactoe/TicTacToe.dart';
import 'package:flutter/material.dart';

void main() => runApp(MyApp());

class MyApp extends StatelessWidget {
  // This widget is the root of your application.
  @override
  Widget build(BuildContext context) {
    return MaterialApp(
      title: 'Flutter Demo',
      theme: ThemeData(
        // This is the theme of your application.
        //
        // Try running your application with "flutter run". You'll see the
        // application has a blue toolbar. Then, without quitting the app, try
        // changing the primarySwatch below to Colors.green and then invoke
        // "hot reload" (press "r" in the console where you ran "flutter run",
        // or simply save your changes to "hot reload" in a Flutter IDE).
        // Notice that the counter didn't reset back to zero; the application
        // is not restarted.
        primarySwatch: Colors.blue,
      ),
      home: MyHomePage(title: 'TicTacToe Demo'),
    );
  }
}

class MyHomePage extends StatefulWidget {
  MyHomePage({Key key, this.title}) : super(key: key);

  // This widget is the home page of your application. It is stateful, meaning
  // that it has a State object (defined below) that contains fields that affect
  // how it looks.

  // This class is the configuration for the state. It holds the values (in this
  // case the title) provided by the parent (in this case the App widget) and
  // used by the build method of the State. Fields in a Widget subclass are
  // always marked "final".

  final String title;

  @override
  _MyHomePageState createState() => _MyHomePageState();
}

class _MyHomePageState extends State<MyHomePage> {
  var _tictactoe=TicTacToeGame();

  void _incrementCounter() {
    setState(() {
      // This call to setState tells the Flutter framework that something has
      // changed in this State, which causes it to rerun the build method below
      // so that the display can reflect the updated values. If we changed
      // _counter without calling setState(), then the build method would not be
      // called again, and so nothing would appear to happen.
      _tictactoe.play();
    });
  }

  @override
  Widget build(BuildContext context) {
    // This method is rerun every time setState is called, for instance as done
    // by the _incrementCounter method above.
    //
    // The Flutter framework has been optimized to make rerunning build methods
    // fast, so that you can just rebuild anything that needs updating rather
    // than having to individually change instances of widgets.
    return Scaffold(
      appBar: AppBar(
        // Here we take the value from the MyHomePage object that was created by
        // the App.build method, and use it to set our appbar title.
        title: Text(widget.title),
      ),
      body: Center(
        // Center is a layout widget. It takes a single child and positions it
        // in the middle of the parent.
        child: Column(
          // Column is also a layout widget. It takes a list of children and
          // arranges them vertically. By default, it sizes itself to fit its
          // children horizontally, and tries to be as tall as its parent.
          //
          // Invoke "debug painting" (press "p" in the console, choose the
          // "Toggle Debug Paint" action from the Flutter Inspector in Android
          // Studio, or the "Toggle Debug Paint" command in Visual Studio Code)
          // to see the wireframe for each widget.
          //
          // Column has various properties to control how it sizes itself and
          // how it positions its children. Here we use mainAxisAlignment to
          // center the children vertically; the main axis here is the vertical
          // axis because Columns are vertical (the cross axis would be
          // horizontal).
          crossAxisAlignment: CrossAxisAlignment.center,
          mainAxisAlignment: MainAxisAlignment.center,
          children: <Widget>[
            Container(
              child: Center(child: Text('${_tictactoe.winner}',
                      style: TextStyle(fontSize: 45),
                      textAlign: TextAlign.center,
                    ),)
            ),
            Row(
              mainAxisAlignment: MainAxisAlignment.center,
              children: <Widget>[
                Container(
                  width: 50,
                  child: Center(child: Text('${_tictactoe.gameState[0]}',
                    style: TextStyle(fontSize: 45),
                    textAlign: TextAlign.center,
                  ),)
                ),
                Container(
                  width: 50,
                  child: Center(child: Text('${_tictactoe.gameState[1]}',
                    style: TextStyle(fontSize: 45),
                    textAlign: TextAlign.center,
                  ),)
                ),
                Container(
                  width: 50,
                  child: Center(child: Text('${_tictactoe.gameState[2]}',
                    style: TextStyle(fontSize: 45),
                    textAlign: TextAlign.center,
                  ),)
                ),
              ],
            ),
            Row(
              mainAxisAlignment: MainAxisAlignment.center,
              children: <Widget>[
                Container(
                  width: 50,
                  child: Center(child: Text('${_tictactoe.gameState[3]}',
                      style: TextStyle(fontSize: 45),
                      textAlign: TextAlign.center,
                    ),)
                ),
                Container(
                  width: 50,
                  child: Center(child: Text('${_tictactoe.gameState[4]}',
                      style: TextStyle(fontSize: 45),
                      textAlign: TextAlign.center,
                    ),)
                ),
                Container(
                  width: 50,
                  child: Center(child: Text('${_tictactoe.gameState[5]}',
                      style: TextStyle(fontSize: 45),
                      textAlign: TextAlign.center,
                    ),)
                ),
              ],
            ),
            Row(
              mainAxisAlignment: MainAxisAlignment.center,
              children: <Widget>[
                Container(
                  width: 50,
                  child: Center(child: Text('${_tictactoe.gameState[6]}',
                      style: TextStyle(fontSize: 45),
                      textAlign: TextAlign.center,
                    ),)
                ),
                Container(
                  width: 50,
                  child: Center(child: Text('${_tictactoe.gameState[7]}',
                      style: TextStyle(fontSize: 45),
                      textAlign: TextAlign.center,
                    ),)
                ),
                Container(
                  width: 50,
                  child: Center(child: Text('${_tictactoe.gameState[8]}',
                      style: TextStyle(fontSize: 45),
                      textAlign: TextAlign.center,
                    ),)
                ),
              ],
            ),
          ],
        ),
      ),
      floatingActionButton: FloatingActionButton(
        onPressed: _incrementCounter,
        tooltip: 'Increment',
        child: Icon(Icons.add),
      ), // This trailing comma makes auto-formatting nicer for build methods.
    );
  }
}

```

## [Flutter Implementation](https://github.com/SoftTouchSolutions/pattern-a-day/tree/master/dart_flutter/tictactoe)

