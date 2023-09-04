This project contains algorithms for trading on QuantConnect.
## Features include:
###  A framework to run a multi-strategy algorithm on QuantConnect 

https://github.com/ari99/multi-strategy-algorithmic-trading/blob/main/frameworkAlgo/myFramework.py

The custom framework allows for improved order tagging, more statistics, and the combined usage of multiple strategies. 

### QuantConnect Algo-Framework Algorithm

Algorithms using the default Algo-Framework.

https://github.com/ari99/multi-strategy-algorithmic-trading/blob/main/frameworkAlgo/genericFrameworkAlgo.py

Reference: https://www.quantconnect.com/docs/v2/writing-algorithms/algorithm-framework/overview 

### Non-Algo-Framework Algorithms

https://github.com/ari99/multi-strategy-algorithmic-trading/blob/main/crossoverAlgo/crossoverAlgo.py

### Use manually traded brokerage history to run a backtest

You can run a backtest using your trading history to see backtest statistics that your brokerage doesn't provide.

https://github.com/ari99/multi-strategy-algorithmic-trading/tree/main/simpleHistory
 
You can them compare your manually traded history with algorithmically traded history using the visualization tool project: 

https://github.com/ari99/backtest_visualization

If you use Schwab, you can generate usable trading history from statements as well as the history csv download using the Schwab history project:
https://github.com/ari99/schwab_history

### Convert the stock history data into a format usage for the visualization tool

https://github.com/ari99/multi-strategy-algorithmic-trading/tree/main/data_maker

