# Introduction

Welcome to day five in the series 23-Days-in-patterns.  In this series, the TicTacToe game is used to break down 23 core design patterns defined in the gang-of-four book: [Design Patterns, Elements of Reusable software](https://www.amazon.co.uk/Design-patterns-elements-reusable-object-oriented/dp/0201633612/ref=sr_1_1?crid=2GX83VIMD6RBQ&keywords=gang+of+four+design+patterns&qid=1579647874&sprefix=gang+of+ffour%2Caps%2C142&sr=8-1).  We also reference the [dofactory.com](https://www.dofactory.com/net/design-patterns) implementations where the designed patterns are summarised.  In this article, we consider our second generative design pattern. Today, while our focus is on the Factory method.

# What is the Factory Method

The Factory pattern has similar features to the Builder and the Strategy pattern. In this article, all subtle differences will be addressed.

In the Factory pattern, instantiation of classes is deferred to the subclasses.  This is similar to the Builder pattern, however, in the Builder pattern, the abstract Builder dictates what products to build while in the Factory method the product is allowed to vary.  In other words, while the Builder pattern differs in the way the products are built the Factory method differs in what products are built.

Another reason the Factory pattern is used is to instantiate objects without using the new keyword.

# Factory Pattern UML

The factory pattern in UML looks like this:

![Factory Pattern](img/factory_uml.png)

# Participating Structure

Similar to the Builder pattern.  There is an abstract structure called the abstract ```Creator``` which has the  ```factoryMethod()``` used to instantiate the class.  This method is therefore called from the ```ConcreateCreator``` class.

In turn, the ``ConcreteCreators``` make use of the ```ConcreteProducts```.

# Intent and Tic-tac-toe Motivation

Consider the overall structure of the  TicTacToe User Interface mini framework below.

![tictactoe ui](img/tictactoe_abstract_simple.png)

Observe the ```ICursesTicTacToeUI``` inherits the ```AbstractTicTacToeUI``` and  uses the Factory method to defer instantiation to disparate concrete classes including the RustCursesTicTacToeUI and the DotNetCursesTicTacToeUI


# Tic-tac-toe Builder Code Structure
Following from code in [Day 3](Day-3---Abstract-Factory-Pattern.md) we add a `ITicTacToeBoardLine` interface and `FlutterTicTacToeBoardLine` realisation of the interface to render the winning strike line and add this as a part of the products to be built. In addition we add two extra classes incuding the `FlutterTicTacToeGWBoard`, `FlutterTicTacToeGWBoardSpace`.  These implement the `ITicTacToeBoard` and `ITicTacToeBoardSpace` respectively and in the practical terms the feature of winning spaces having the yellow background.


```dart

class FlutterTicTacToeBoardLine implements ITicTacToeBoardLine{

  TicTacToeGame _tictactoe;
  FlutterTicTacToeBoardLine(TicTacToeGame tictactoe) { 
    this._tictactoe=tictactoe; 
  } 

  @override
  Widget render(){
    return Center(
      child: CustomPaint( //                       <-- CustomPaint widget
        size: Size(162, 162),
        painter: MyPainter(this._tictactoe),
      ),
    );

  }
}

class MyPainter extends CustomPainter { //         <-- CustomPainter class
  TicTacToeGame _tictactoe;
  MyPainter(TicTacToeGame tictactoe) { 
    this._tictactoe=tictactoe; 
  } 
  @override
  void paint(Canvas canvas, Size size) {
    final w0p1 = Offset(0, 26);
    final w0p2 = Offset(162, 26);
    final w1p1 = Offset(0, 82);
    final w1p2 = Offset(162, 82);
    final w2p1 = Offset(0, 135);
    final w2p2 = Offset(162, 135);
    final w3p1 = Offset(26, 0);
    final w3p2 = Offset(26, 162);
    final w4p1 = Offset(82, 0);
    final w4p2 = Offset(82, 162);
    final w5p1 = Offset(135, 0);
    final w5p2 = Offset(135, 162);
    final w6p1 = Offset(0, 0);
    final w6p2 = Offset(162, 162);
    final w7p1 = Offset(162, 0);
    final w7p2 = Offset(0, 162);
    final paint = Paint()
      ..color = Colors.red
      ..strokeWidth = 4;
    switch (this._tictactoe.windex) {
      case 0:
        canvas.drawLine(w0p1, w0p2, paint);  
        break;
      case 1:
        canvas.drawLine(w1p1, w1p2, paint);  
        break;
      case 2:
        canvas.drawLine(w2p1, w2p2, paint);  
        break;
      case 3:
        canvas.drawLine(w3p1, w3p2, paint);  
        break;
      case 4:
        canvas.drawLine(w4p1, w4p2, paint);  
        break;
      case 5:
        canvas.drawLine(w5p1, w5p2, paint);  
        break;
      case 6:
        canvas.drawLine(w6p1, w6p2, paint);  
        break;
      case 7:
        canvas.drawLine(w7p1, w7p2, paint);  
        break;
      default:
    }
  }

  @override
  bool shouldRepaint(CustomPainter old) {
    return (this._tictactoe.windex!=-1);
  }
}


abstract class ITicTacToeBoardLine {
  Widget render();
}


class FlutterTicTacToeGWBoard implements ITicTacToeBoard{
  TicTacToeGame _tictactoe;
  FlutterTicTacToeGWBoardSpace _space;
  FlutterTicTacToeBoardLine _lines;

  FlutterTicTacToeGWBoard(TicTacToeGame tictactoe) { 
    this._tictactoe=tictactoe;
    this._space=this.getBoardSpace(); 
    this._lines=this.buildLines();
  }

  @override
  ITicTacToeBoardSpace getBoardSpace(){
    return new FlutterTicTacToeGWBoardSpace(this._tictactoe);
  }

  @override
  ITicTacToeBoardLine buildLines(){
    return new FlutterTicTacToeBoardLine(this._tictactoe);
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
        Stack(
          children:<Widget>[
            Column(
              crossAxisAlignment: CrossAxisAlignment.center,
              mainAxisAlignment: MainAxisAlignment.center,
              children:<Widget>[
              for (var x in [0,1,2])
                Row(
                  mainAxisAlignment: MainAxisAlignment.center,
                  children: <Widget>[
                    for(var y in [0,1,2])
                      this._space.render(x*3+y)
                  ],
                )
              ]
            ),
            //this._lines.render(),            
          ],
        ),
      ]
    );
    
  }
}



class FlutterTicTacToeGWBoardSpace implements ITicTacToeBoardSpace{

  TicTacToeGame _tictactoe;
  FlutterTicTacToeGWBoardSpace(TicTacToeGame tictactoe) { 
    this._tictactoe=tictactoe; 
  } 


  @override
  Widget render(int idx){
    // print('${(this._tictactoe.windex!=-1)?this._tictactoe.winstates[this._tictactoe.windex]:'chill'}');
    return Container(
      decoration: BoxDecoration(
        color: (this._tictactoe.windex!=-1 
                && this._tictactoe.winstates[this._tictactoe.windex].contains(idx))
                ?Colors.yellow:Colors.white, 
        border: Border.all(
          color: Colors.black,
          width: 1,
        ),
        borderRadius: BorderRadius.circular(6)
      ),
      margin: const EdgeInsets.all(3),
      width: 50,
      height:50,
      child: Center(child: Text('${_tictactoe.gameState[idx]}',
        style: TextStyle(fontSize: 45),
        textAlign: TextAlign.center,
      ),)
    );

  }
}
```


# [Tic-tac-toe Application](http://apps.softtouchsolutions.net/apps/flutter/tictactoe)


A few adjustments are made to the game strategy class, `TicTacToeGame.dart`.
A variable was added to keep track of the winning spaces array and then assigned when we check that the last move was a winning move.


```dart

  bool isWinState() {
    var winstate=false;
    for(var i=0;i<this.winstates.length;i++){
      if(gameState[winstates[i][0]]!='-' && gameState[winstates[i][0]]==gameState[winstates[i][1]] && gameState[winstates[i][1]]==gameState[winstates[i][2]]){
        this.windex=i;
        winstate=true;
        break;
      }
    }
    return winstate;
  }

```

This episode witnessed the creation of two types of Tic Tac Toe board user interfaces which differ from each other in the way in which each game ends.  The games can be found [here](http://apps.softtouchsolutions.net/apps/flutter/tictactoe/linewin) and [here](http://apps.softtouchsolutions.net/apps/flutter/tictactoe) and the complete article lives [here](https://github.com/SoftTouchSolutions/pattern-a-day/wiki/Day-4---Builder-Pattern).


The interfaces were achieved using our first generative design pattern involving the Builder and Abstract Factory design patterns. We switch between the glow and line version by setting the `glow` parameter to `true` or `false`.  The Tic Tac Toe board user interface, however, is still called from our main dart file with a single line of code as follows:

```dart
...
body: Center(
// Center is a layout widget. It takes a single child and positions it
// in the middle of the parent.
child: FlutterTicTacToeUI().getBoard(_tictactoe,true).render()
),
...
```

There are however a few concerns with the resulting code.  The major concern is a violation of one of the SOLID design principles. The term code smell has been coined for code like this.  These are unhealthy pieces of programming that tend to violate coding best practices.  Can anyone identify any code smells and which SOLID principle or other principles are being violated?  The major concern will be addressed in a later article. A hint is that the code smell for this major concern can be found in the [FlutterTicTacToeGWBoard](https://github.com/SoftTouchSolutions/pattern-a-day/blob/flutter_builder_pattern/dart_flutter/tictactoe/lib/design_patterns/abstract_factory/Board/FlutterTicTacToeGWBoard.dart) class. 

