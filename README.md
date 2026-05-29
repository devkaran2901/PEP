The main idea is to simplify all debts by calculating the net balance of each person instead of considering every transaction separately.

For each transaction, subtract the amount from the payer's balance and add it to the receiver's balance. After processing all transactions:

A negative balance means the person owes money.
A positive balance means the person should receive money.
A zero balance means the person is already settled and can be ignored.

Once the net balances are known, the original transaction history becomes irrelevant. The problem reduces to matching people who need to pay with people who need to receive.

To minimize the number of transactions, we settle balances directly between debtors and creditors. Since there can be multiple ways to pair them, we use DFS with Backtracking to explore different settlements. At each step, we choose one unsettled person and try to settle their balance with every person having the opposite sign balance.

By recursively exploring all valid pairings and keeping the solution with the fewest transfers, we obtain an optimized set of transactions that settles all debts while minimizing the total number of money transfers.
