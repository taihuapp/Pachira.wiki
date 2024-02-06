Pachira can connect to financial institutions by utilizing Direct Connect.  All related functionalities are under the menu 'Direct Connect'.

Please note, there are certain risks using 'Direct Connect', according to this [blog article by Steven Danneman](https://blog.securityinnovation.com/digital-side-door).

### Master Password
In Pachira, all direct connection information are protected with a separate 'Master Password'.  To setup a master password, simply select 'Direct Connect -> Create Master Password'.  One can change or delete a master password.  Deleting a master password would delete all the direct connection information protected by the Master Password.

### Financial Institutions
Direct Connect provides a link between a Pachira account and an account within a particular financial institution.  Once a master password is setup, one need to manage the list of financial institutions.

Select Direct Connect -> Financial Institutions will bring up a dialog for managing the list of financial institutions.  The top panel is the list of financial institutions can be used in Pachira.  The bottom panel contains a list of pre-loaded financial institutions.  To use any in the bottom panel, select it and click import.  It will show up in the top panel and ready to be used.

If a financial institution is not in the pre-loaded list, one can look it up at  [Gnucash Wiki](https://wiki.gnucash.org/wiki/OFX_Direct_Connect_Bank_Settings) or at [OFX Home](https://www.ofxhome.com/).  

### Direct Connections
Once a financial institution is setup in Pachira, Direct Connection(s) can be added to the financial institution, by selecting 'Direct Connect -> Direct Connections'.  Each direct connection have its own name, a corresponding financial institution, a user name, and a password.  Multiple direct connections with different user name and password combinations can be associated with a single financial institution.

### Account Direct Connection
Once a direct connection is properly setup, one can link it to an Pachira account.  First select the account in the main window.  Then select 'Direct Connect -> Set Account Direct Connection'.  It brings up a 'Edit Direct Connection' dialog, select the appropriate direct connection, the available accounts for that direct connection will be listed.  Select the right one and click save.

### Download Account Transactions
After link an account to a direct connection, the account transactions now can be downloaded.  Note that the download only download transactions since the later of the previous download, or last account reconciliation date.

If one manually entered transactions before the download, the downloaded transactions will still show up as duplicates.  One can right click the download transaction and select 'merge'.

### Alternative to Direct Connect
If for whatever reason one does not want to or cannot use Direct Connect.  There is an alternative to download transactions using web access.  Many financial institutions allow online users to export transactions in Microsoft Money (.OFX) format through web browsers.  Pachira can import the downloaded .OFX files.  But please try not to mix downloading with Direct Connect and importing web downloaded .OFX files.  Some institutions (PNC for example) use different transaction ID in Direct Connect and in web downloaded .OFX files.

****

Prev: [Import Transaction CSV](https://github.com/taihuapp/Pachira/wiki/Import-Transaction-CSV)
