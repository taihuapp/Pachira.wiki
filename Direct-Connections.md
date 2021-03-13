Pachira can connect to financial institutions by utilizing direct connections.    And all related functionalities are under the menu 'Direct Connect'.

Please note, there are certain risks using 'Direct Connect', according to this [blog article by Steven Danneman](https://blog.securityinnovation.com/digital-side-door).

### Master Password
In Pachira, all direct connection information are protected with a separate 'Master Password'.  To setup a master password, simply select 'Direct Connect -> Create Master Password'.  If a master password was selected, one can delete it or change it.  Deleting a master password would delete all the direct connection information protected by the Master Password.

### Financial Institutions
Direct Connect provides a link between a Pachira account and an account within a particular financial institution.  Once a master password is setup, one need to manage the list of financial institutions.

Select Direct Connect -> Financial Institutions will bring up a dialog for managing the list of financial institutions.  The top panel is the list of financial institutions can be used in Pachira.  The bottom panel contains a list of pre-loaded financial institutions.  To use any in the bottom panel, select it and click import.  It will show up in the top panel and ready to be used.

If a financial institution is not in the pre-loaded list, one can look it up at [OFX Home](https://www.ofxhome.com/) or [Gnucash Wiki](https://wiki.gnucash.org/wiki/OFX_Direct_Connect_Bank_Settings#OFX_DirectConnect_information_download).
 Some financial institutions have multiple entries in the ofxhome directory, one may need try and error to find the correct one.  For example, among three different PNC entries listed, I found the only https://www.oasis.cfree.com/4501.ofxgp working properly.

### Direct Connections
Once a financial institution is setup in Pachira, Direct Connection(s) can be added to the financial institution, by selecting 'Direct Connect -> Direct Connections'.  Each direct connection have its own name, financial institution, user name, and password.  Multiple direct connections with different user name and password combinations can be associated with a single financial institution.

### Account Direct Connection
Once a direct connection is properly setup, one can link an account to it.  First select the account in the main window.  Then select 'Direct Connect -> Set Account Direct Connection'.  It brings up a 'Edit Direct Connection' dialog, select the appropriate direct connection, the available accounts for that direct connection will be listed.  Select the right one and click save.

### Download Account Transactions
After link an account to a direct connection, the account transactions now can be downloaded.  Note that the download only download transactions since the later of the previous download, or last account reconcilation date.

If one manually entered transactions before the download, the downloaded transactions will still show up as duplicates.  One can right click the download transaction and select 'merge'.

### Alternative to Direct Connect
If for whatever reason one does not want to use direct connect.  There is an alternative to download transactions using web access.  Many financial institutions will allow online users to export transactions in Microsoft Money (.OFX) format.  Pachira can import downloaded .OFX files.
