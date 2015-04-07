* # CMPUT 301 Team 12 Project Milestones

 ### Section 1: Project Milestones and requirements
 1.	Milestone 1: Project Part 2 – Design and Documentation
      1.	Team Due Date: Tuesday February 10, 2015
      1.	Milestone Due: Friday February 13, 2015
      1.	Deliverables:
           1.	Story Board
           1.	Use Cases + appropriate test cases
           1.	Project Milestones(this document)
           1.	Competitive/related software 
           1.	Appropriate LISENCE
      1.	Description:
 	     1. This is just the main design documentation and theoretical implementation of the project.   We will build around this to develop the actual software later on.

 ~
 2 weeks
 ~

 1.	Milestone 2: Project Part 3 – Object Oriented Analysis and Design
      1.	Team Due Date: Tuesday February 17, 2015
      1.	Milestone Due Date: Monday February 23, 2015
      1.	Deliverables:
           1.	Address and Feedback from TA from previous project Milestone(milestone 1)
           1.	UML diagram (Computer Drawn) of project Classes.
      1.	Description:
           1.	This milestone is necessary to determine all required data Classes, as well as provide important framework for project organization and implementation.
           1.	If we are to use DBMS software, we must gain explicit permission from an instructor, as well as be able to argue our case.

 ~
 3 weeks
 ~

 1.   	Milestone 3: Project part 4 – Application prototype
         1.	First Team Due Date: Tuesday March 3, 2015 
         1.	Second Team Due Date: Tuesday March 10, 2015
         1.	Milestone Due Date: Monday March 16, 2015
         1.	Deliverables:
             1.	Address Feedback from previous milestone(Milestone 2)
             1.	Source code created by the team that supports at least half the requirements and is synchronized with the Use Cases and UML documentation.  
                  By March 13: 
                  - be able to add a basic claim (no tags or destinations)   
                  - be able to login and create a new account  
                  - be able to submit/approve/return claims  
                  - be able to add comments/see comments  
                  - be able to add an item (but no picture)  
                  - be able to display all created information  
             1.	Source code will need to be run in lab so it must use appropriate API  
             1.	Each code file must have a short documentation explaining its use and necessity within the context of the application.
             1.	Provide J-Unit test cases for the implemented source-code.
             1.	Provide proper credit to any source code used that was not created by team12.
             1.	Updated Milestone document with any changes 
         1.	Description:
             1.	Half-way prototype of the app. This prototype should be almost complete.  It contains half the requirements which run smoothly and as required.  They must show the user what the application can do, as well as provide enough information to the user so that they may give us feedback on its condition, success, or failure in meeting his requirements.

1.	Milestone 4 - Project Part 5 : Final Prototype  
     1.First Team Due Date: Tuesday March 24, 2015   
     1.	Second Team Due Date: Tuesday March 31, 2015  
     1.	Milestone Due Date: Tuesday April 7, 2015  
     1.Deliverables:  
         	1. Address feedback from TA
         	1. Working source-code with all requirements met
 		1. Proper documentation.
 		1. J-Unit test cases for code
 		1. Updated use cases and specifications of functionality
 		1. OO-design.  UML diagram update to match project completed
            1. Refactored design.
            1. Power use estimation
            1. Document software reuse and properly cite source
            1. Demo presentation
            1. BONUS: VIDEO DEMO
    1.	Description:
        1.	Final copy of application.

1. Milestone 5 - future iterations: Upgrades
    1. Team Due Date: Tuesday April 28, 2015 
    1. Milestone Due Date: Friday May 1, 2015
    1. Deliverables:
        1. New Requirements
        1. Refactoring
        1. Improve Efficiency
        1. Improve Clarity

### Section 2:  Code Description and Timeframes.
 1.	Data Structures:
     1.	Claim
     1. Expense
     1.	User
         1.	Timeframe: 3-4 week
         1.	Description: Creating the required classes for the other activities to access.  All the methods for Claims, Expenses and User information will be required in these classes.  This is important for activity access, as well as later editing and modifying claims and expenses.

 1.	New User/Edit User
     1.	Timeframe: 1-2 days
     1.	Description: Creating and editing a user. If the user does not have an account, He will be able to create one.  If he does, he can change his password.

 1. Adding/Editing/Deleting a claim:
     1.	Timeframe: 1-2  days
     1.	Description: Accessing appropriate data class that contains the information required to create, edit or delete a claim.   

 1.	Adding/Editing/Deleting expense:
     1.	Timeframe:1-2 Days
     1. Description: Accessing appropriate Data Class to delete, edit and add new claims.

 1.	Taking a picture of receipt:
     1.	Timeframe: 1-2 Days
     1.	Description: Taking a picture of the receipt for a particular expense and add it to the specific claim Expense item.

 1.	Creating Account/Forgotten Password:
     1.	Timeframe: 1-2 Days
     1.	Description: Each user class will have attributes for email/password.  If the user forgets their password and requires it, it will be emailed to him.(new password if we have time to implement)  

 1.	Login/User Handling: 		
     1.	Timeframe: 1-2 Days
     1.	Description: Create a new user and check if the username/email is already in use. If it is, let the user know to select a different username.(MUST BE CONNECTED ONLINE TO CREATE USER to make sure there are no duplicates created offline.)

 8.	Geolocation: 		
     1.	Timeframe: 2-3 Days
     1.	Description: add the geolocation feature to the app. make sure it is working. 

 9.	Refactoring and wrap-up: 		
     1.	Timeframe: 1-2 Days
     1.	Description: finish everything and make sure code is working.  wrap everything up and make sure everything is ready for submission.

 1. Logout Function
    1. Timeframe: 2-3 days
    1. Description: add in every menu the ability to log out, have status of the work area saved, and be returned to the login page.

 1. Edit User Function
    1. 1-2 days
    1.Description: add in every menu the ability to change a users home geolocation, the user name and the password

 1. Forgot My Password Function
    1. 1 day
    1. Description: add a link the user can press so that they can retrieve a lost password

 1. Improve Map Activity Layout
    1. 2-3 days
    1. Description: add special icons so that the home location, destinations location(s), and expense item location(s) can be differentiated on a map.