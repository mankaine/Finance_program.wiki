# IMPORTING TRANSACTIONS
#### MOVING IN

Okay, let's talk about importing transactions. Each file that is to be imported must follow a specific format, shown in this .txt.

###### 2016_8_aug.txt
<pre><code>                            August 2016 Transactions                            
--------------------------------------------------------------------------------
                                    Revenues                                    
--------------------------------------------------------------------------------
Day       Account                       Description              Price      Flow
--------------------------------------------------------------------------------
 7        Cash                          For The Hat              $    20.00 +
 4        Cash                          For Allowance                100.00 +
Net Revenues ................................................... $   120.00
                                                                  ----------

                                    Expenses                                    
--------------------------------------------------------------------------------
Day       Account                       Description              Price      Flow
--------------------------------------------------------------------------------
 4        Fast Food                     McDonald's               $     1.52 -
 5        Clothing                      JCPenny                        0.86 -
 5        Clothing                      JCPenny                       28.35 -
 6        Car Maintenance               Pep Boys                     223.65 -
 7        Fast Food                     The Hat                        7.94 -
Net Expenses ................................................... $   293.11
                                                                  ----------
Net Income ..................................................... $  -173.11
                                                                  ==========</code></pre>
It's important to note that the transactions imported carry important information for each transaction. The day, account, description, price, and flow attributes of each transaction line is imported, as is the top line for month and year - everything else, including the file name, is irrelevant for the importer when converting data.

Now we should tell the compiler to import the data. 
Import the absolute file address through the main menu.

<pre><code>MAIN MENU:
1. Enter Transactions
2. Edit Transactions
3. Import Transactions
4. Export Transactions
5. View Transactions
6. Budget Accounts
7. Access Settings
8. Exit

Your input: 
 not among options. Reenter an integer
Your input: 3

========== MOVING TO IMPORT MENU ==========

Select file to import: /Users/mankaine/Documents/finances/transactions/8_aug.txt
Searching for file...
File '/Users/mankaine/Documents/finances/transactions/8_aug.txt' does not exist. Try again

Select file to import: /Users/mankaine/Documents/finances/transactions/2016_8_aug.txt
Searching for file...
File found
Import file? yes</code></pre>

The file name must exist in the system directory and have a name ending with .txt in order to be valid.

Now that the user selects to import the file, the program will print back the progress of importing transactions. If something goes wrong the user will get a message indicating so. Otherwise, s/he will get back questions about how to display the transactions, and then the transactions themselves.
<pre><code>========== Importing transactions ==========

========== Opening and reading files ==========

========== File Closed ==========

========== Displaying Options ==========
Sort by [d]ate, [a]ccount, d[e]scription, [p]rice, or [f]low? d
Display in reverse? no

========== Displaying Transactions for Month 8, Year 2016 ==========

Day   Account              Description          Price      Flow
--------------------------------------------------------------------------------
  4   Cash                 For Allowance        $   100.00 +
  4   Fast Food            McDonald's                 1.52 -
  5   Clothing             JCPenny                    0.86 -
  5   Clothing             JCPenny                   28.35 -
  6   Car Maintenance      Pep Boys                 223.65 -
  7   Cash                 For The Hat               20.00 +
  7   Fast Food            The Hat                    7.94 -

Edit a transaction? no
Return to main menu? yes</code></pre>

