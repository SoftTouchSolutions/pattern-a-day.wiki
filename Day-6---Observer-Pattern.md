

# Introduction 

Welcome to day six in the series 23-Days-in-patterns.  In this series, the TicTacToe game is used to break down 23 core design patterns defined in the gang-of-four book: [Design Patterns, Elements of Reusable software](https://www.amazon.co.uk/Design-patterns-elements-reusable-object-oriented/dp/0201633612/ref=sr_1_1?crid=2GX83VIMD6RBQ&keywords=gang+of+four+design+patterns&qid=1579647874&sprefix=gang+of+ffour%2Caps%2C142&sr=8-1).  We also refer the [dofactory.com](https://www.dofactory.com/net/design-patterns) implementations from which the designed patterns are summarised.  In this session the mini UI-kit series started on [Day 3](Day-3---Abstract-Factory.md) with the [Abstract Factory pattern](Day-3---Abstract-Factory.md), is concluded in today's workshop with the Observer pattern.

# What is the Observer pattern?

The observer pattern simulates a publisher-subscriber system where multiple subscriber objects register to a publisher object and for each publication by the publisher all subscribers are notified and can, therefore, perform multiple actions per subscriber.

# Observer Pattern UML

The Observer Pattern in UML looks like this:

![Observer Pattern](https://github.com/SoftTouchSolutions/pattern-a-day/wiki/img/observer_uml.png)

# Participating Structure 

This pattern has two major players, the Subscriber and the Subject.  The Subscriber is also known as the Observer while the Subject can also be referred to as the Publisher.   

Multiple Observers may be attached to a single Subject and listens for changes in the Subject.  Each of the corresponding parties has abstractions and concrete classes.

Each Observer is attached to a corresponding Subject such that when the Subject state changes, the `Notify()` method calls the `Update()` method on all attached Observers.

# Intent and Tic-tac-toe Motivation 

In today's workshop, the final phase of the TicTacToe design is implemented where the User Interaction feature is made fully functional.

The Abstract UI kit is reused to varying degrees and we have seen the implementation on three different platforms:
1. The Flutter platform (using dart)
2. The Microsoft ASP.NET Blazor platform (using C#) and 
3. The NCurses (terminal-based) platform (using C#)
In this session, both Blazor platform User event wire-up and NCurses platform implementation are explored.  

The mini-UI Kit series started with the overall design of the User Interface Abstract Factory.  Recall the UI-kit  workflow below

![input interface](https://github.com/SoftTouchSolutions/pattern-a-day/wiki/img/uiworkflow.PNG)

The initial classes for the UI were represented as follows.
![input interface](https://github.com/SoftTouchSolutions/pattern-a-day/wiki/img/input_tree.png)

The workshop today focuses on the last two tasks of the overall workflow.  That is, on the ActivateUserInput and RespondToUserInput aspects of the mini-UI kit. You may have already guessed how these fall in line with the Observer pattern.  Here the Subject is represented with the `AbstractTicTacToeInputMethod` publisher and the Observer with the `AbstractTicTacToeInputAction` which subscribes to the `AbstractTicTacToeInputMethod`.  

Using the [Factory method](Day-5---Factory-Pattern.md) we again embed two different types of Subscribers and Publishers.  The `AbstractTicTacToeTextInputMethod` publisher, with the corresponding `AbstractTicTacToeTextInputAction` subscriber and the `AbstractTicTacToeMouseInputMethod` publsiher and corresponding `AbstractTicTacToeTextInputMethod`.  The class structure along with the abstractions is in the illustration below.

![User Interface classes](https://github.com/SoftTouchSolutions/pattern-a-day/wiki/img/input_method.png)

Notice that there are three Concretions for each Abstraction instead of two.  The third concretion represents a generic/default concretion.   Assuming each Factory concretion is a switch case, then the third concretion i.e. `FlutterInputMethod` and `FlutterInputAction` represents the default implementation. The following TicTacToe User interface input Observer design is derived.

![User Input Observer design](https://github.com/SoftTouchSolutions/pattern-a-day/wiki/img/input_observer.png)

Also, observe that in the initial designs, the Flutter UIKit was used as the concrete classes.  However, in this session, the focus was shifted away from flutter implementation to the NCurses and Blazor platforms.  Thus the observer pattern concretions can be substituted with the various UI-kits as was done having both Blazor and NCurses concretions.  This pattern has been observed in previous sessions within the mini-UI kit series and this is the idea behind the Abstract Factory pattern.  The concept is using a single Abstract Factory abstraction various Kits can be manufactured.  However, let us not deviate from the Observer pattern as this has been covered in [Day 3](Day-3---Abstract-Factory.md).  It is, however, mentioned here as the generative pattern consisting of the Abstract Factory, Factory and Observer patterns are super-imposed within today's session and this explains the degree of complexity in the UML diagram.

An approximation to the overall UI-kit design is shown in the representation below.

![UI Framework](https://github.com/SoftTouchSolutions/pattern-a-day/wiki/img/ui_framework.png)

This is considered an approximation because, in the figure above, the User Interaction is being used by User Interface components. In the above figure particularly, this is shown to be the `AbstractTicTacToeBoardSpace` whereas in practice it can be any UI component, either the Board or the BoardSpace components developed in this mini-series.

# Tic-tac-toe Observer Code Structure

To fully implement the Observer pattern, two changes are made to the TicTacToeGame strategy class.

First, the User Interaction logic was added to implement the gameplay between a human and the computer.  Previous TicTacToe implementations so far have been computer versus computer simulations.

```csharp
public class TicTacToeGame:ITicTacToeStrategy {
     ...
         public void gamePlay(int idx=-1){
            if(this.isWinState()||this.isBoardFilled())this.reset();
            if(idx!=-1){
                this.XTurnToPlay=false;
                if(this.gameState[idx].Equals("-")){
                    this.gameState[idx]="X";
                }else return;
                if(this.isWinState()){
                    this.winner="X Wins";
                    return;
                }else if(this.isBoardFilled()){
                    this.winner="game was a draw";
                    return;
                }
            }
            this.getNextState();
        }
    ...
}
```

![user interaction changes](https://github.com/SoftTouchSolutions/pattern-a-day/wiki/img/interaction_diff.png)

Secondly, reference is made to a new method in the TicTacToeGame strategy class.  The method `gameStarted()`,  is used to display startup information by checking if the game has been started.
  
```csharp
        public bool gameStarted() {
            return this.gameState.ToList().Contains("X")
                || this.gameState.ToList().Contains("O");
        }
```
The observers comprised the following classes:
- `DNCInputAction`
- `DNCMouseInputAction`
- `DNCTextInputAction`

and the publishers were as follows:
- `DNCInputMethod`
- `DNCMouseInputMethod`
- `DNCTextInputMethod`

Interestingly, the NCurses system merges the handling of text and mouse input such that the mouse input is considered as text input having different properties.  As such can be handled similarly, in which case, only the generic `DNCInputMethod` and `GenericInputAction` classes needed to be applied.

# Tic-tac-toe Application 
Two full TicTacToe games were made.  One using the terminal-based NCurses library and one using Microsoft ASP.NET Blazor platform.  Both libraries were based on C#.  

The User Interaction feature on the  Blazor platform did not follow the observer pattern implementation as the Event system within Blazor did not have a friendly mapping to our Observer interface.  As such, an easier event wire-up supplied by Blazor was used.  The down-side was that the use of keyboard events was not implemented due to limitations posed by Blazor.  The limitation was that Blazor events were based on user input HTML tags. Therefore the `BlazorTicTacToeBoardSpace` had to have `Button` components to enable mouse-click and input element to enable key-press events. Furthermore, the text-input element would need to have a focus. A workaround this was to revert to using javascript DOM events and have Blazor receive them using the Javascript-Blazor inter-operation, but this wasn't attempted in this session.  Therefore only the mouse-click event was implemented for the Blazor platform.

**`BlazorTicTacToeBoard.razor`**
```csharp
...
<BlazorTicTacToeBoardSpace Idx=i TicTacToe="tictactoe" @onclick=@(()=>PlayGame(idx))/>
    private void PlayGame(int idx=-1)
    {
        tictactoe.gamePlay(idx);
    }
...
```

For the NCurses case we made use of the [dotnet-curses](https://github.com/MV10/dotnet-curses) package which implements a wrapper for the Unix NCurses terminal user interface library.  The Abstract Factory downstream concretions were implemented as follows:

**`DNCTicTacToeBoard.cs`**

```csharp
using System;
using Mindmagma.Curses;

namespace tictactoeweb.Shared.DesignPatterns{

    public class DNCTicTacToeBoard
    {
        private TicTacToeGame _tictactoe=new TicTacToeGame();
        private DNCInputMethod _iListener;
        private static IntPtr _screen;

        public DNCTicTacToeBoard(){
            _screen = NCurses.InitScreen();
            _iListener=new DNCInputMethod(_tictactoe);
            _iListener.Attach(new DNCInputAction(this,_iListener,"TicTacToeTextAction"));
            NCurses.NoDelay(_screen, true);
            NCurses.NoEcho();
            // some terminals require this to differentiate mouse "keys" from random keyboard input
            NCurses.Keypad(_screen, true);
        }

        public void Render(){
            NCurses.Clear();
            NCurses.MoveAddString(0, 0, "Click a button or use QWE-ASD-ZXC keys.");
            NCurses.MoveAddString(2, 0, _tictactoe.winner);
            for(int i=0;i<9;i++){
                DNCTicTacToeBoardSpace.Render(_tictactoe,i);
            }
            NCurses.Move(NCurses.Lines - 1, NCurses.Columns - 1);
        }

        public void Play(){

            this.Render();

            // not reporting mouse movement?
            // https://stackoverflow.com/questions/52047158/report-mouse-position-for-ncurses-on-windows/52053196
            // https://stackoverflow.com/questions/7462850/mouse-movement-events-in-ncurses

            var eventsToReport =
                CursesMouseEvent.BUTTON1_CLICKED |
                CursesMouseEvent.BUTTON2_CLICKED |
                CursesMouseEvent.REPORT_MOUSE_POSITION;

            var availableMouseEvents = NCurses.MouseMask(eventsToReport, out uint oldMask);
            //int i=2;
            bool exit = false;
            bool update = true;
            while(!exit)
            {
                switch(NCurses.GetChar())
                {
                    case CursesKey.MOUSE:
                        try
                        {
                            NCurses.GetMouse(out MouseEvent mouse);
                            // NCurses.MoveAddString(3, 0, $"{mouse.x.ToString("000")}  {mouse.y.ToString("000")}");
                            DNCTicTacToeBoardSpace.PlayMouse(_tictactoe,mouse);
                            update = true;
                        }
                        catch (DotnetCursesException)
                        {
                            // no events in the queue
                        }
                        break;

                    case (int)'Q':
                    case (int)'q':
                        _tictactoe.gamePlay(0);
                        _iListener.Notify();
                        break;
                    case (int)'W':
                    case (int)'w':
                        _tictactoe.gamePlay(1);
                        _iListener.Notify();
                        break;
                    case (int)'E':
                    case (int)'e':
                        _tictactoe.gamePlay(2);
                        _iListener.Notify();
                        break;
                    case (int)'A':
                    case (int)'a':
                        _tictactoe.gamePlay(3);
                        _iListener.Notify();
                        break;
                    case (int)'S':
                    case (int)'s':
                        _tictactoe.gamePlay(4);
                        _iListener.Notify();
                        break;
                    case (int)'D':
                    case (int)'d':
                        _tictactoe.gamePlay(5);
                        _iListener.Notify();
                        break;
                    case (int)'Z':
                    case (int)'z':
                        _tictactoe.gamePlay(6);
                        _iListener.Notify();
                        break;
                    case (int)'X':
                    case (int)'x':
                        _tictactoe.gamePlay(7);
                        _iListener.Notify();
                        break;
                    case (int)'C':
                    case (int)'c':
                        _tictactoe.gamePlay(8);
                        _iListener.Notify();
                        break;
                    case -1:
                        // no input received
                        break;

                    default:
                        //textListener.Notify();
                        exit =true;// i--==0?true:false;
                        break;
                }

                if (update)
                {
                    // NCurses.Move(NCurses.Lines - 1, NCurses.Columns - 1);
                    // NCurses.Refresh();
                    _iListener.Notify();
                    update = false;
                }
            }
        }
    }
}
```

**`DNCTicTacToeBoardSpace.cs`**
```csharp
using System;
using System.Linq;
using System.Collections.Generic;
using System.Collections;
using Mindmagma.Curses;

namespace tictactoeweb.Shared.DesignPatterns{

    public class DNCTicTacToeBoardSpace
    {
        private static IntPtr _Win;
        private static string[] ky={"Q","W","E","A","S","D","Z","X","C"};
        private static int voff=4,hoff=2,sw=10,sh=5;

        public static void Render(TicTacToeGame tictactoe, int i){
            int j=i/3,k=i%3;
            _Win=NCurses.NewWindow(sh, sw, voff+(j*sh-1), hoff+(k*sw-1));
            NCurses.Refresh();
            NCurses.Box(_Win,(char)0,(char)0);
            NCurses.WindowRefresh(_Win);
            if(!tictactoe.gameStarted()){
                BoxText(ky[i]);
            }else
            if( (tictactoe.windex!=-1 
                && tictactoe.winstates[tictactoe.windex].ToList().Contains(i)) ){
                    NCurses.StartColor();
                    NCurses.InitPair(1,CursesColor.RED,CursesColor.YELLOW);
                    NCurses.AttributeOn(NCurses.ColorPair(1));
                    BoxText(tictactoe.gameState[i]);
                    NCurses.AttributeOff(NCurses.ColorPair(1));
                }
            else{
                    BoxText(tictactoe.gameState[i]);
            }
        }
        public static void PlayMouse(TicTacToeGame tictactoe, MouseEvent me)
        {
            for(int i=0;i<9;i++){
                int j=i/3,k=i%3;
                if(voff+j*sh<me.y && voff+j*sh+sh>me.y && hoff+k*sw<me.x && hoff+k*sw+sw>me.x)
                    tictactoe.gamePlay(i);
            }
        }

        public static void BoxText(string text)
        {
            int y,x;
            NCurses.GetMaxYX(_Win,out y,out x);
            y/=2;x/=2;
            x-=text.Length/2;
            NCurses.MoveWindowAddString(_Win,y,x,text);
            NCurses.WindowRefresh(_Win);
        }
    }
}
```

Observe that User interaction is handled by the `DNCTicTacToeBoard` class by initialising the `DNCInputMethod` and attaching the `DNCInputActionMethod`.

The `Main()` method calls the `DNCTicTacToeBoard.play()` that renders the board and spaces and listens for both keyboard and mouse inputs.

**`Program.cs`**
```csharp
static void Main(string[] args)
{
    try
    {
        tictactoe.Play();
    }
    finally
    {
        NCurses.EndWin();
    }
}
```
The `DNCInputAction` responds to notifications from `DNCInputMethod` simply by rerendering the board.

**`DNCInputMethod`**
```csharp
using System;

namespace tictactoeweb.Shared.DesignPatterns{

  /// <summary>

  /// The 'Subject' abstract class

  /// </summary>

  public class DNCInputMethod : AbstractInputMethod
  {
      protected TicTacToeGame _subjectState;
 
    // Gets or sets subject state

    public TicTacToeGame SubjectState
    {
      get { return _subjectState; }
      set { _subjectState = value; }
    }
    public DNCInputMethod(TicTacToeGame tictactoe){
        this.SubjectState=tictactoe;
    }
  }
 
 }
```
**`DNCInputAction`**
```csharp
  public class DNCInputAction : AbstractInputAction
  {
    protected string _name;
    protected TicTacToeGame _observerState;
    protected DNCInputMethod _subject;
    private DNCTicTacToeBoard _tictactoe;

    public DNCInputAction(DNCTicTacToeBoard tictactoe, DNCInputMethod subject, string name)
    {
      this._tictactoe=tictactoe;
      this._name=name;
      this._subject=subject;
    }
    public override void Update()
    {
      _observerState = _subject.SubjectState;
      _tictactoe.Render();
    }
```

# Summary

Today's workshop saw the implementation of the complete TicTacToe game which incorporated the user interaction.

The user interaction feature was implemented using the Observer pattern.  

The Blazor TicTacToeGame can be played [here](http://apps.softtouchsolutions.net/apps/blazor/tictactoegame/). The full article lives [here](https://github.com/SoftTouchSolutions/pattern-a-day/wiki/Day-6---Observer-Pattern). Below are some screenshots.

![Blazor TicTacToe game](https://github.com/SoftTouchSolutions/pattern-a-day/wiki/img/ui_kit_blazor_demo.png)

![Ncurses TicTacToe game](https://github.com/SoftTouchSolutions/pattern-a-day/wiki/img/dnc_demo.png)
