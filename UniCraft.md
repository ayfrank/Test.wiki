## Architecture

[![](https://raw.githubusercontent.com/ayfrank/UniCraft/master/docs/Architecture1_0.png)](https://raw.githubusercontent.com/ayfrank/UniCraft/master/docs/Architecture1_0.png)

## Framework
The framework can be divided into two main branches: **Strategy** and **Tactics**.

### Strategy
It is the "brain" of the framework. The Strategy decides every game frame _what_ to do.

It is an abstract class, its main methods are `compute()` and `performActionsOfThisStep()`.

`performActionsOfThisStep()` iterates on a collection of Tactic and calls for each Tactic the own `execute()` method.

In order to define a concrete Strategy it is necessary to implement the `compute()` method which should create the collection of Tactic to execute evrey game frame.