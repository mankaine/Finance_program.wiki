# TRANSACTION ENTRY

## Transaction Entry from the Main Menu
<pre><code>

========== FINANCE PROGRAM ==========

MAIN MENU:
1. Enter Transactions
2. Edit Transactions
3. Import Transactions
4. Export Transactions
5. View Transactions
6. Budget Accounts
7. Access Settings
9. Exit

Your input: 1</code></pre>

Every time the user chooses a number from 1 to 9 the interpreter executes the appropriate code. If there are no transactions, however, the user can only access the Settings, Import Transactions, and Enter Transactions. The break phrase doesn't apply here; the option to exit serves the same purpose.

# ENTERING TRANSACTIONS
When the user selects option 1, s/he may choose to edit by month or individually. Selecting by month means only having to enter the month and year once, and individually every single time. The former is more useful for entering transactions within the same month and year, as those two values will stay the same.

Starting here the user can enter the kill phrase and return to the main menu.

<pre><code>========== ENTERING TRANSACTIONS ==========
Enter [i]ndividually or by [m]onth? a
a is an invalid choice. Choose either i or m
Enter [i]ndividually or by [m]onth? i

========== Entering by individual transaction ==========
</code></pre>

Regardless of choice, the interpreter prompts the user to enter the remaining information: cash flow, date, description, account, and price. If there are specific problems, the user will have to enter an acceptable value before s/he can move on, or can enter the kill phrase to break out.

<pre><code>========== Journalizing New Entry ==========
Cash flow: [p]ositive or [n]egative? p

Year: 2016
Month (number): 8
Day: 29

Account: Food
Description: Arby's

Price: 5.29

Updated transaction:
Attribute:   Date       Account              Description           Price      Flow
Information:  8/29/2016 Food                 Arby's               $      5.29 +
</code></pre>

Since the user may have made a mistake entering the transactions, the option to edit a transaction is now presented. 
<pre><code>Edit transaction? yes
Enter attribute to edit (type in 'Delete' to remove transaction): flow

Enter new cash flow
Cash flow: [p]ositive or [n]egative? n

Updated transaction:
No.  Date       Account                       Description              Price     
--------------------------------------------------------------------------------
  0.  8/29/2016 Food                          Arby's                   $     5.29 -
if Delete was selected, confirmation is that the previous item in the list is displayed

Edit transaction again? no
Enter new transaction? yes
</code></pre>
We can now start entering new transactions again.
<pre><code>
========== Journalizing New Entry ==========
Cash flow: [p]ositive or [n]egative? p

Year: 2016
Month (number): 8
Day: 20

Account: Salary
Description: Memes, Inc.

Price: 500.00

Updated transaction:
Attribute:   Date       Account              Description           Price      Flow
Information:  8/20/2016 Salary               Memes, Inc.          $    500.00 +

Edit transaction? no
Enter new transaction? no
</code></pre> The user can now choose to go to the main menu by refusing to enter new transactions.
<pre><code>========== RETURNING TO MAIN MENU ==========

MAIN MENU:
1. Enter Transactions
2. Edit Transactions
3. Import Transactions
4. Export Transactions
5. View Transactions
6. Budget Accounts
7. Access Settings
8. Access Settings
9. Exit

Your input: 1</code></pre>And now we'll enter transactions again.
<pre><code>========== ENTERING TRANSACTIONS ==========
Enter [i]ndividually or by [m]onth? m</code></pre>
By entering transactions by month, the user provides the compiler with the year and month for the following financial events. <pre><code>========== Entering by month ==========
Year: 2016
Month (number): 7
========== Entering Transactions for the Year 2016, Month 7 ==========
========== Entering New Transaction ==========
Cash flow: [p]ositive or [n]egative? p

Day: 20

Account: Salary
Description: Memes, Inc.

Price: 500.00

Updated transaction:
Attribute:   Date       Account              Description           Price      Flow
Information:  7/20/2016 Salary               Memes, Inc.          $    500.00 +

Edit transaction? no
Enter new transaction for month 7, year 2016? yes
========== Entering New Transaction ==========
Cash flow: [p]ositive or [n]egative? n

Day: 23

Account: Memes
Description: Bad Luck Brian

Price: 300.00

Updated transaction:
Attribute:   Date       Account              Description           Price      Flow
Information:  7/23/2016 Memes                Bad Luck Brian       $    300.00 -

Edit transaction? no
Enter new transaction for month 7, year 2016? no</code></pre> Once we are satisfied with our edits, we can return to the main menu. <pre><code>========== RETURNING TO MAIN MENU ========== </code></pre>