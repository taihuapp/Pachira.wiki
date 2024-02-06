In pachira, transactions can also be imported through .csv files.
This is quite convenient for handle certain repetitive transactions.

First create a csv file with following column headings on the first row:

* Account Name
* Date
* Action
* Category
* Payee
* Security Name
* Amount
* Quantity

The remaining file would contain transactions to be imported.
Any line with empty Account Name or empty Date would be skipped.
Currently, only the folllowing Action types are supported:


|Action|Description|
|------|-----------|
|BUY   |Buy shares |
|SELL  |Sale shares|
|DIV|Cash dividend|
|REINVDIV|Reinvest dividend|
|INTINC|Interest income|
|REINVINT|Reinvest interest|
|CGLONG|Long-term capital gain|
|CGMID|Mid-term capital gain|
|CGSHORT|Short-term capital gain|
|REINVLG|Reinvest long-term capital gain|
|REINVMD|Reinvest mid-term capital gain|
|REINVSH|Reinvest short-term capital gain|
|DEPOSIT|Deposit into the account|
|WITHDRAW|Withdraw from the account|

****

Prev: [Reminder](https://github.com/taihuapp/Pachira/wiki/Reminder)

Next: [Direct Connection](https://github.com/taihuapp/Pachira/wiki/Direct-Connection)

