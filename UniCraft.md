## Architecture

[![](https://raw.githubusercontent.com/ayfrank/UniCraft/master/docs/Architecture1_0.png)](https://raw.githubusercontent.com/ayfrank/UniCraft/master/docs/Architecture1_0.png)

## Framework
The framework can be divided into two main branches: **Strategy** and **Tactics**.

### Strategy
It is the "brain" of the framework. The Strategy decides every frame of the game _what_ to do.

It is an abstract class, its main methods are `compute()` and `performActionsOfThisStep()`.

compute() is a final method that iterate on a collections of Tactic and call

In order to define a concrete Strategy it is necessary to redifine performActionsOfThisStep()