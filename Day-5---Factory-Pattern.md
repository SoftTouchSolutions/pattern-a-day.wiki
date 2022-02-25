# Introduction

Welcome to day five in the series 23-Days-in-patterns.  In this series, the TicTacToe game is used to break down 23 core design patterns defined in the gang-of-four book: [Design Patterns, Elements of Reusable software](https://www.amazon.co.uk/Design-patterns-elements-reusable-object-oriented/dp/0201633612/ref=sr_1_1?crid=2GX83VIMD6RBQ&keywords=gang+of+four+design+patterns&qid=1579647874&sprefix=gang+of+ffour%2Caps%2C142&sr=8-1).  We also reference the [dofactory.com](https://www.dofactory.com/net/design-patterns) implementations where the designed patterns are summarised.  In this article, we consider our second generative design pattern, while our focus is on the Factory method.

# What is the Factory Method?

The Factory pattern has similar features to the Builder and the Strategy pattern. In this article, all subtle differences will be addressed.

In the Factory pattern, instantiation of classes is deferred to the subclasses.  This is similar to the Builder pattern, however, in the Builder pattern, the abstract Builder dictates what products to build while in the Factory method the product is allowed to vary.  In other words, while the Builder pattern differs in the way the products are built the Factory method differs in what products are built.

Another reason the Factory pattern is used is to instantiate objects without using the new keyword.

# Factory Pattern UML

The factory pattern in UML looks like this:

![Factory Pattern](img/factory_uml.png)

# Participating Structure

Similar to the Builder pattern.  There is an abstract structure called the abstract ```Creator``` which has the  ```factoryMethod()``` used to instantiate the class.  This method is therefore called from the ```ConcreateCreator``` class. In turn, the `ConcreteCreators` make instantiate the `ConcreteProducts`.

# Intent and Tic-tac-toe Motivation

Consider the overall structure of the  TicTacToe User Interface mini framework below.

![tictactoe ui](img/tictactoe_abstract_simple.png)

Observe the ```ICursesTicTacToeUI``` inherits the ```AbstractTicTacToeUI``` and  uses the Factory method to defer instantiation to disparate concrete classes including the ```RustCursesTicTacToeUI``` and the ```DotNetCursesTicTacToeUI```

Also, observe that each of these have the products that they create, namely, the ```RustCursesTicTacToeBoard``` and the ```DotNetCursesTicTacToeBoard```.  Each of these being derived from the ```ITicTacToeBoard``` abstraction.  Note that the semblance to the Strategy pattern stems from the fact that the products being built in the Builder and Factory patterns all have respective abstractions.  Thus, the structure of the Products is similar to the structure of the Strategy pattern however in terms of the intention, while the other abstractions tend to have a stronger structural function the Strategy pattern abstractions has a stronger behavioural function.  Notwithstanding all the abstractions considered have both structural and behavioural elements.

# Tic-tac-toe Factory pattern code structure.

So far, all prior articles in this series have been based on the Flutter framework, however, the mini UI kit-series is geared toward a platform-neutral mini UI that would be easy or straight forward to implement in other platforms.  

The mini-UI-kit design was therefore ported over to the Microsoft ASP.Net Blazor (DotNet Blazor or Blazor for short) platform.  After having to conform to the new rules of engagement as well as leveraging the benefits of following the Blazor platform, a bulk of the design artefacts namely the abstractions became redundant. The abreast concretions  however, which translated to ```.razor``` components, followed the design patterns as though the abstractions were present.  

Indeed, due to psychological effects of moving from Microsoft ASP.NET core 2.x to ASP.NET core 3.x, two UI frameworks were developed. The first being a server-side DotNet Blazor implementation and the second, a client-side DotNet Blazor implementation.  The server-side maintained the legacy abstraction while the client-side implementation  filtered only necessary implementations.   Although both implementations have basic functionality, they lack the modularity that is consistent with the DRY principle.  The solution for this is to create a front-end component library thereby reusing the same User Interface components across server and client projects.

The three reasons why it was necessary to filter the abstract implementation and discard the super-classes are as follows. 

Firstly, simply because the main function of the abstraction  which is dependency injection had already be achieved with Blazor's dependency injection implementation.

Therefore what followed was that the `TicTacToeGame` instance is efficiently added at web host startup and later injected into the components as given in the snippet below.

**`program.cs`**
```csharp
...
public static async Task Main(string[] args)
{
    var builder = WebAssemblyHostBuilder.CreateDefault(args);
    builder.Services.AddScoped<TicTacToeGame>();
    builder.RootComponents.Add<App>("app");
    await builder.Build().RunAsync();
}
...
```

Notice the `TicTacToeGame` strategy being added as a service for the Host engine and later injected into the UI component `BlazorTicTacToeBoard.razor`.  Recall also, that `BlazorTicTacToeBoard` is one of the concrete products which is produced by the mini-UI Abstract Factory interface. These super classes had implementations that were made redundant by ASP.NET Blazor's DI system.

**`BlazorTicTacToeBoard.razor`**

```csharp
...
@inject TicTacToeGame tictactoe
...
```

While preserving the core architecture and interface dictated by the discarded abstractions, the final client-side Blazor implementation consisted of three classes, the `TicTacToeGame` strategy and the  UI component classes namely `BlazorTicTacToeBoard` and `BlazorTicTacToeBoardSpace`.  For the sake of simplicity and speed, the `BlazorTicTacToeBoardLine` component was not used and left for a later revision.

The second reason why the abstraction was discarded was that it is recommended that in order to propagate loose coupling of objects, it is a recommended Software Engineering practice to favour composition over inheritance.  That is, if there is sufficient reason, use composition instead of inheritance.   

This loose coupling enabled full composition of objects created by inheritance most notably the TicTacToeGame strategy.

The third reason is that the decoupling of the abstractions also enabled the pure abstraction along with the TicTacToeGame strategy to be seperately implemented as a library to be shared by the any DotNet implementation requiring a TicTacToeGame strategy and UI. Hence, sharable across the DotNetBlazorTicTacToeUI and DotNetCursesTicTacToeUI factories. 

Notice however that though in the client implementation followed this rule and discarded the abstract inheritance, the discarded inherited interface is maintained.

The rule of thumb followed in this implementation is that a good mapping can be achieved in whichever platform the UI is ported to as long as the platform supports UI component structures.  

Before recent times, default web implementations do not have explicit component structures.  Recent front-end frameworks however, such as Flutter, Vue, React and Angular have added the much-needed component architecture into their frameworks.  While the rest incorporate css, javascript and html, Flutter on the other hand maintains a pure dart implementation of the component architecture. Furthermore, Microsoft ASP.NET Blazor, as we mentioned earlier, incorporates css and html but attempts to replace javascript with C# in the Blazor component architecture.

# [Tic-tac-toe Application](http://apps.softtouchsolutions.net/apps/blazor/tictactoe)

In addition to dependency injection discussed in the preceding sections, the DotNet Blazor implementation was characterised by the implementations described in following paragraphs.

No changes were made to `TicTacToeGame` strategy injected into the `BlazorTicTacToeBoard` component.   However, the dart version was converted to a Csharp version.

Next, the actual UI components themselves were initialised using Blazor's component lifecycle rather than through the constructor.

Finally, observe that the razor component files, which consisted the UI class components, also had html and css elements however no reference was made to javascript as the "code-behind" used C#.


**`BlazorTicTacToeBoard.razor`**

```csharp
@namespace tictactoeweb.Shared.DesignPatterns

@inject TicTacToeGame tictactoe

<style>
  .main-board {
    width: 40%;
    background: #add8e6;
}
.grid-container {
    display: grid;
    grid-template-columns: 1fr 1fr 1fr;
    grid-template-rows: 1fr 1fr 1fr;
    grid-template-areas: ". . ." ". . ." ". . .";
  }

  .boardspace {
    background-color: red;
    width: 100%;
    padding-top: 90%; /* 1:1 Aspect Ratio */
    position: relative; /* If you want text inside of it */
  }

  .text {
    position: absolute;
    top: 0;
    left: 0;
    bottom: 0;
    right: 0;
    text-align: center;
    font-size: 5vw;
 }

</style>
<h1>@tictactoe.winner</h1>
    <div class="main-board">
        <div class="grid-container">
        @for (int i=0;i<9;i++)
        {
          <BlazorTicTacToeBoardSpace Idx=i TicTacToe="tictactoe"/>
        } 
        </div>
    </div>
<button class="btn btn-primary" @onclick="PlayGame">Click me</button>

@code {
  private BlazorTicTacToeBoardSpace space;
  private BlazorTicTacToeBoardLine lines;
    protected override void OnInitialized()
    {
      this.space=this.getBoardSpace(); 
      this.lines=this.buildLines();
    }

    public BlazorTicTacToeBoardSpace getBoardSpace(){
      return new BlazorTicTacToeBoardSpace();
    }

    private void PlayGame()
    {
        tictactoe.gamePlay();
    }
    public BlazorTicTacToeBoardLine buildLines(){
      return new BlazorTicTacToeBoardLine();
    }
}
```
**`BlazorTicTacToeBoardSpace.razor`**

```csharp

@namespace tictactoeweb.Shared.DesignPatterns

<style>
  .boardspace {
    width: 100%;
    padding-top: 90%; /* 1:1 Aspect Ratio */
    position: relative; /* If you want text inside of it */
  }
  .usered {
    background-color: red;
  }
  .usewhite {
    background-color: hotpink;
    border-radius: 4px;
    border-color: black;
  }

 }

</style>
<div class="@( (TicTacToe.windex!=-1 
                && TicTacToe.winstates[TicTacToe.windex].Contains(Idx))
                ?"boardspace usewhite":"boardspace usered" )">
    <div class="text">@TicTacToe.gameState[Idx]</div>
</div >

@code
{
    [Parameter]
    public int Idx { get; set; }
    [Parameter]
    public TicTacToeGame TicTacToe { get; set; }

}
```

# Summary

In today's session, we stepped back to implement the mini UI toolkit we implemented using Flutter on a different platform, that is, on the DotNet Blazor platform.

We show that using the patterns considered so far, a consistent implementation is achievable.  

At the same time, we indulged in two Blazor implementations.  A server and client-side Blazor implementation.  This afforded the opportunity of discarding abstract components of the design while keeping in sync with the Abstract Factory interface for the Blazor client implementation in particular.

While, the direct Factory products of the `ICursesTicTacToeUI` were not implemented in this episode, the tone was set by the core structure seen in the `DotNetBlazorTicTacToeUI` abstract factory imlementation.   This is because at this point also there is a generative structure being developed in the form of embedding the Factory pattern within the Abstract Factory.

We are also able to decouple the abstract-interface aspects of the UI-kit from the Concrete DotNet Blazor razor component UI products ensuring that the abstract interface remains free of platform dependency and reusable in the `ICursesTicTacToeUI` case.

![DotNet Blazor tic-tac-toe](img/blazor_demo.png)

The game output shown in the illustration above can be launched [here](http://apps.softtouchsolution.net/apps/blazor/tictactoe), and this article and source code can be found [here](https://github.com/SoftTouchSolutions/pattern-a-day/wiki).
