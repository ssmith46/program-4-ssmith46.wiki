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

If the user enters a series of tokens that are not currently mapped to any particular executable command, the CommandFactory will instead create an "ErrorCommand" that explains to the user that their last input was not understood. This gives the user a chance to re-enter the tokens that in an effort to find an executable command, while receiving feedback for the failed input. 

The full list of executable commands the simulation supports, as well as possible text to create these commands, is given below:

- AddStockCommand -> (add stock):
     - This command allows users to add a stock to the simulation by specifying things such as starting stock price, stock symbol, and      number of shares. This is an interactive command, meaning that once it is executed, the user will be prompted for further input in order to complete its purpose. 

- BuyStockCommand -> (buy stocks):
     - This command allows users to buy stocks that currently have remaining shares available for purchase on the market. This is an interactive command, meaning that once it is executed, the user will be prompted for further input in order to complete its purpose.

- DepositCommand -> (deposit)
- DoneCommand -> (exit)
- FluctuateStocksCommand -> (fluctuate stocks)
- ListPortfolioCommand -> (list portfolio)
- ListStocksCommand -> (see market)
- LogoutCommand -> (logout)
- MistakeCommand -> (an unsupported string of text)
- OptionsCommand -> (options)
- SellStockCommand -> (sell stocks)
- SetSeedCommand -> (set seed)
- WithdrawCommand -> (withdraw)

