# CMPUT 301 Team 12 Project Milestones

* * * 1. Actual numbers don't matter, just that it's a number
* * * ⋅⋅1. Ordered sub-list
* * * 4. And another item.
* * * ## Section 1: Project Milestones and requirements
* * * 1.	Milestone 1: Project Part 2 – Design and Documentation
* * * ⋅⋅*	Team Due Date: Tuesday February 10, 2015
* * * ⋅⋅1	Milestone Due: Friday February 13, 2015
* * * ⋅⋅1	Deliverables:
* * * 	Story Board
* * * 	Use Cases + appropriate test cases
* * * 	Project Milestones(this document)
* * * 	Competitive/related software 
* * * 	Appropriate LISENCE
* * * ⋅⋅1.	Description:
* * * 	This is just the main design documentation and theoretical implementation of the project.   We will build around this to develop the actual software later on.
* * * ~
* * * 2 weeks
* * * ~
* * * 1.	Milestone 2: Project Part 3 – Object Oriented Analysis and Design
* * * ⋅⋅1.	Team Due Date: Tuesday February 17, 2015
* * * ⋅⋅1.	Milestone Due Date: Monday February 23, 2015
* * * ⋅⋅1.	Deliverables:
* * * 	Address and Feedback from TA from previous project Milestone(milestone 1)
* * * 	UML diagram (Computer Drawn) of project Classes.
* * * ⋅⋅1.	Description:
* * * 	This milestone is necessary to determine all required data Classes, as well as provide important framework for project organization and implementation.
* * * 	If we are to use DBMS software, we must gain explicit permission from an instructor, as well as be able to argue our case.
* * * ~
* * * 3 weeks
* * * ~

* * * 1.	Milestone 3: Project part 4 – Application prototype
* * * ⋅⋅1.	First Team Due Date: Tuesday March 3, 2015 
* * * ⋅⋅1.	Second Team Due Date: Tuesday March 10, 2015
* * * ⋅⋅1.	Milestone Due Date: Monday March 16, 2015
* * * ⋅⋅1.	Deliverables:
* * * 	Address Feedback from previous milestone(Milestone 2)
* * * 	Source code created by the team that supports at least half the requirements and is synchronized with the Use Cases and UML documentation.
* * * 	Source code will need to be run in lab so it must use appropriate API
* * * 	Each code file must have a short documentation explaining its use and necessity within the context of the application.
* * * 	Provide J-Unit test cases for the implemented source-code.
* * * 	Provide proper credit to any source code used that was not created by team12.
* * * 	Updated Milestone document with any changes 
* * * ⋅⋅1.	Description:
* * * 	Half-way prototype of the app. This prototype should be almost complete.  It contains half the requirements which run smoothly and as required.  They must show the user what the application can do, as well as provide enough information to the user so that they may give us feedback on its condition, success, or failure in meeting his requirements.
* * * 	See Section 2 for specific code deadlines.
* * *  ~
* * * 3.5 weeks
* * * ~

* * * 1.	Milestone 4 - Project Part 4 : Final Prototype
* * * ⋅⋅1.	First Team Due Date: Tuesday March 24, 2015 
* * * ⋅⋅1.	Second Team Due Date: Tuesday March 31, 2015
* * * ⋅⋅1.	Milestone Due Date: Tuesday April 7, 2015
* * * ⋅⋅1.	Deliverables:
* * * 	Address feedback from TA
* * * 	Working source-code with all requirements met
* * * 	Proper documentation.
* * * 	J-Unit test cases for code
* * * 	Updated use cases and specifications of functionality
* * * 	OO-design.  UML diagram update to match project completed
* * * 	Refactored design.
* * * 	Power use estimation
* * * 	Document software reuse and properly cite source
* * * 	Demo presentation
* * * 	BONUS: VIDEO DEMO
* * * ⋅⋅1.	Description:
* * * 	Final copy of application.


## Section 2:  Code Description and Timeframes.
1.	Data Structures:
⋅⋅1.	Claim
⋅⋅1.	Expense
⋅⋅1.	User
	Timeframe: 3-4 week
	Description: Creating the required classes for the other activities to access.  All the methods for Claims, Expenses and User information will be required in these classes.  This is important for activity access, as well as later editing and modifying claims and expenses.

1.	New User/Edit User
⋅⋅1.	Timeframe: 1-2 days
⋅⋅1.	Description: Creating and editing a user. If the user does not have an account, He will be able to create one.  If he does, he can change his password.

1.	Adding/Editing/Deleting a claim:
⋅⋅1.	Timeframe: 1-2  days
⋅⋅1.	Description: Accessing appropriate data class that contains the information required to create, edit or delete a claim.   

1.	Adding/Editing/Deleting expense:
⋅⋅1.	Timeframe:1-2 Days
⋅⋅1.	Description: Accessing appropriate Data Class to delete, edit and add new claims.

1.	Taking a picture of receipt:
⋅⋅1.	Timeframe: 1-2 Days
⋅⋅1.	Description: Taking a picture of the receipt for a particular expense and add it to the specific claim Expense item.

1.	Creating Account/Forgotten Password:
⋅⋅1.	Timeframe: 1-2 Days
⋅⋅1.	Description: Each user class will have attributes for email/password.  If the user forgets their password and requires it, it will be emailed to him.(new password if we have time to implement)

1.	Login/User Handling: 		
⋅⋅1.	Timeframe: 1-2 Days
⋅⋅1.	Description: Create a new user and check if the username/email is already in use. If it is, let the user know to select a different username.(MUST BE CONNECTED ONLINE TO CREATE USER to make sure there are no duplicates created offline.)
