Welcome to the frontend-disco wiki!

Plan: 
FrontEnd
	Login 
	Accounts
		View transactions  
	Move Money
		transfers (where to where)
		etransfers (from what account to what recepient)
	ToolBar: 
		Logout 
		Accounts 
		Move money 
BackEnd: 
	Endpoints: 

Use cases: 
	Login : 				-> Enter Creds 
						-> Click Login 

	View Checking account : 		-> Login 
						-> Click "Accounts" 
						-> Select "Checking" 
						-> Application displays account name, type, balance, and lists recent transactions 

	Move money from savings to checking:	-> Login 
						-> Select "Move Money" 
						-> Select "Transfer" 
						-> Select "Savings" in the "from" section
						-> Select "Checking" int the to section. Enter the funds to transfer (in $). Amount must be within the account balance. 
						-> click on "move money"
						-> application displays confirmation page of the transfer details 
						-> click on "Confirm" 

	Send etranfer: 				-> Login 
						-> Select "Move Money" 
						-> Select "eTransfer" 
						-> Enter recepient email address 
						-> Enter security question 
						-> Enter password 
						-> Application displays confirmation page of the transfer details 
						-> Click on "Confirm" 
