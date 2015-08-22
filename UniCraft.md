## Architecture

[![](https://raw.githubusercontent.com/ayfrank/UniCraft/master/docs/Architecture1_0.png)](https://raw.githubusercontent.com/ayfrank/UniCraft/master/docs/Architecture1_0.png)

## Framework
The framework can be divided into two main branches: **Strategy** and **Tactics**.

### Strategy
It is the "brain" of the framework. The Strategy decides every frame of the game _what_ to do.

It is an abstract class, its main methods are `compute()` and `performActionsOfThisStep()`.

`performActionsOfThisStep()` just iterates on a collection of Tactic and call the method execute() of the Tactic class.

In order to define a concrete Strategy it is necessary to redifine performActionsOfThisStep()