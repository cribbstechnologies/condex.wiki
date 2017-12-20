Start the application 
```
$ python main.py
```
## Show Commands

### show coins
Display all available coin pairs on the exchange.

### show stats
Display text representation of the current value of the index and the individual percentage distributions and values of any coins held in the index.

### show index
Display visual representation of the current value of the index and the individual percentage distributions and values of any coins held in the index.

## Index Commands

### index add (coin) (percentage) (lock)
Add a new coin into the index

Parameters
* coin - the desired coin symbol to add  
* percentage - the desired percentage (as a number) of the index the new coin should be allocated  
* lock - boolean (true/false) value to lock the desired % of a coin and prevent it being adjusted when other coins are added/updated  

### index update (coin) (percentage) (lock)
Update a coin within the index  

Parameters
* coin - the desired coin symbol to update  
* percentage - the new desired percentage of the index the coin should be allocated  
* lock - boolean (true/false) value to lock the desired % of a coin and prevent it being adjusted when other coins are added/updated  

### index remove (coin)
Remove a coin from the index

Parameters
* coin - the desired coin symbol to update

### index threshhold (percentage)
Change the re-balance threshold percentage within the index

Parameters
* percentage - the new percentage a coin can move from it's desired percentage before it becomes eligible to be re-balanced

### index rtime (tickcount)
Change the frequency the index performs a rebalance 

Parameters
* tickcount - number (in minutes) between each rebalance

