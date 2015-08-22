## Architecture

[![](https://raw.githubusercontent.com/ayfrank/UniCraft/master/docs/Architecture1_0.png)](https://raw.githubusercontent.com/ayfrank/UniCraft/master/docs/Architecture1_0.png)

## Framework
The framework can be divided into two main branches: **Strategy** and **Tactics**.

### Strategy
It is the "brain" of the framework. The Strategy decides every game frame _what_ to do.

It is an abstract class, its main methods are `compute()` and `performActionsOfThisStep()`.

`performActionsOfThisStep()` iterates on a collection of Tactic and call the method execute() of the Tactic class.

In order to define a concrete Strategy it is necessary to implement the compute() method which should call the Strategy method addTactic(Tactic*) to create the collection of Tactic to execute every game frame.