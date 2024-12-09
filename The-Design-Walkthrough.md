This project follows the below sequence of events on a loop for the duration of the Simulation run:

- Prompt for user input.
- Parse user input for executable command arguments.
- Create an executable command and execute it.


These events are explained more thoroughly below:

# Prompt for user input

Users will be asked to enter some sort of input, as indicated by the command they are currently executing. An example of this would be the booting up of the program, and being prompted for login information. This prompt will be indicating to the user that their login credentials are necessary to proceed. These prompts are given in English, and meant to be understandable by those with little specialized knowledge in any particular field. 

# Parse user input for executable command arguments

After the user has provided some input as prompted based on the current state of the simulation, this input must be parsed in an effort to find useful executable commands. This is done entirely by the "CommandFactory" class. This class takes a string of input, and parses the whitespace from the command, in an effort to find space separated tokens, indicating the action the user would like to take within the simulation. After this command is parsed, the CommandFactory class determines which executable Command the user wishes to execute next.

# Create an executable command and execute it.

The CommandFactory accomplishes this by performing string comparisons for the entered tokens, and those that correlate with executable commands. This process was designed to allow a little bit of wiggle room for the user to choose from a few options when choosing the next executable command. An example of this would be entering "show market" instead of "see market". Both of these commands seek to list the available stocks in the stock market, so the CommandFactory accepts either option and created an executable "ListStocksCommand" object. 

If the user enters a series of tokens that are not currently mapped to any particular executable command, the CommandFactory will instead create a "MistakeCommand" that explains to the user that their last input was not understood. This gives the user a chance to re-enter the tokens that in an effort to find an executable command, while receiving feedback for the failed input. 

The full list of executable commands the simulation supports, as well as possible text to create these commands, is given below:

- AddStockCommand -> (add stock):
     - This command allows users to add a stock to the simulation by specifying things such as starting stock price, stock symbol, and      number of shares. This is an interactive command, meaning that once it is executed, the user will be prompted for further input in order to complete its purpose. 

- BuyStockCommand -> (buy stocks):
     - This command allows users to buy stocks that currently have remaining shares available for purchase on the market. This is an interactive command, meaning that once it is executed, the user will be prompted for further input in order to complete its purpose.

- DepositCommand -> (deposit):
     - This command allows users to update their trader's account balance by adding more money to their account. This is an interactive command, meaning that once it is executed, the user will be prompted for further input in order to complete its purpose.

- DoneCommand -> (exit):
     - This command allows users to end the running program that is the simulation. Upon executing this command, the simulation will end, and all entered data will be reset. This includes all traders, stocks, transactions, and fluctuations that were made during this run of the simulation.

- FluctuateStocksCommand -> (fluctuate stocks):
     - This command allows users to randomly update the stock prices of the stocks currently available on the market. This includes any stocks that have been added by users, as well as those that have been hardcoded into the program. The algorithm that fluctuates the stock prices is given below:
          - If the price of the stock is less than $50, there is a 25% chance the fluctuation will result in a negative change. 
          - If instead the stock price is above $1,000,000, there is a 100% chance the fluctuation will result in a negative change.
          - Finally, if the price of the stock is between the above two mentioned values ($50 <= stockPrice <= $1,000,000), then there is a 50% chance the fluctuation will result in a negative change. 
     - While this algorithm may not result in pure randomness, it allows the simulation to achieve a more user friendly experience, as stock prices will not grow to such large amounts, or shrink to such small amounts, that their overall dollar value becomes meaningless. 
     - This is an interactive command, meaning that once it is executed, the user will be prompted for further input in order to complete its purpose.

- ListPortfolioCommand -> (list portfolio):
     - This command allows the user to see their current account balance, as well as the stocks that they currently own shares of. The data that gives statistics on the stocks will be presented in the form of a legible table, listing things such as the stock symbol, the last change the stock price experienced (in the form of a signed percentage), the number of shares currently owned of that specific stock, and the total worth of this invested stock amount. This command is non interactive, meaning that once it is executed, all the changes it will make will happen behind the scenes, and out of view of the user. 

- ListStocksCommand -> (see market):
     - This command is very similar to the previously mentioned "ListPortfolioCommand", but instead of listing statistics on the stocks within a trader's portfolio, the table presents the user with statistics on all the available stocks currently on the market within the simulation. This command is non interactive, meaning that once it is executed, all the changes it will make will happen behind the scenes, and out of view of the user. 

- LogoutCommand -> (logout):
     - This command switches out the currently logged in user of the simulation, and allows the user to login as either a different trader, or create a different trader account entirely. This is an interactive command, meaning that once it is executed, the user will be prompted for further input in order to complete its purpose.

- MistakeCommand -> (an unsupported string of text):
     - This command serves as the safety net, in the chance that a user enters a string of input that has no distinguishable value to the CommandFactory parsing the command for executable inputs. The user will be prompted with a friendly error message explaining that their input was not understood, and the simulation will continue as normal.

- OptionsCommand -> (options):
     - This command allows the user to see all the available commands they are able to execute within the main menu section of the simulation. This command presents the user with small descriptions about what each command does, and potential text inputs they can enter to create and execute one of these commands. 

- SellStockCommand -> (sell stocks):
     - This command allows user to sell stocks that they currently hold in their portfolio. The value of the sale that the user makes is then added to their trader's account balance as a positive value. This is an interactive command, meaning that once it is executed, the user will be prompted for further input in order to complete its purpose.

- SetSeedCommand -> (set seed):
     - This command allows users to change either the random number generator seed of the simulation, or change the market violence of the simulation. By default, the market will change with fluctuations -10% < change < +10%. This maximum fluctuation can be changed by changing the violence of the market. Whatever the market violence is set to will be the the bounds on both positive and negative changes of stock prices. This is an interactive command, meaning that once it is executed, the user will be prompted for further input in order to complete its purpose.

- WithdrawCommand -> (withdraw):
     - This command allows users to change the amount of money that they currently have in their account balance. Users will be prompted for the amount they would like to withdraw, allowing up to and including the amount of money they hold in their account. Users will be prevented from withdrawing more than this amount, as this would result in a negative value in their account. This is an interactive command, meaning that once it is executed, the user will be prompted for further input in order to complete its purpose.

All of these above commands inherent from the same Base "Command" class. This parent class contains the ".execute()" method, which all children override. This allows the return type of the CommandFactory to remain "Command" while the specific instructions that this command will carry out rely on the subclass that the CommandFactory assigned the Command to. This process works because of the polymorphism features that C++ allows with subclass inheritance. Since each subclass contains the executable code specific to the command it seeks to execute within the simulation, the Simulator class is able to receive and execute it as a "Command" and that code is able to be carried out.

After a command has been created and executed, the process described above is repeated, and the user is re-prompted for input.