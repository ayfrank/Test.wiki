## Architecture

[![](https://raw.githubusercontent.com/ayfrank/UniCraft/master/docs/Architecture1_0.png)](https://raw.githubusercontent.com/ayfrank/UniCraft/master/docs/Architecture1_0.png)

## Framework
The framework can be divided into two main branches: **Strategy** and **Tactics**.

### Strategy
It is the "brain" of the framework. The strategy decides every frame of the game _what_ to do.
It is an abstract class, its main methos are `compute()` and `preformActionsOfThisStep()`.