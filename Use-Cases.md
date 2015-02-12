##Use Case List

###Loging In
#####[login-001]
Use Case Name: Login 
Participating Actors: Claimant  
Goal: Claimant logs in to previously created account   
Trigger: Claimant opens the app  
Precondition: N/A  
Postcondition: The Claimant object is available to other use cases  
Basic Flow:  
1)	System displays a prompt for the user's email address   
2)	User enters account email address    
3)      System displys the number of claims awaiting to be approved and waits for user to choose to manage their own claims, or to go approve waiting claims.  
4)      User chooses to be a **Claimant** or an **Approver**.  
5)	System retrieves the **Claims** associated to the **Claimant** if they chose to manage their own claims, otherwise System retrieves the **Claims** associated to the **Approver**. System displays summary info of **Claims**.       
Exceptions:  
2.	No account registered with that user name   
2.1.	Prompt to choose a different user name or create a new account   
Qualities: N/A  
Includes: N/A  
Extends: N/A    
Notes: N/A  
Open Issues: N/A

#####[login-002]
Use Case Name: AddAccount  
Participating Actors: Claimant  
Goal: Claimant creates a new account   
Trigger: Claimant clicks the "create account" button  
Precondition: None 
Postcondition: New Claimant account gets created  
Basic Flow:  
1)	System opens page with blank field for username    
2)	**Claimant** enters email account and clicks enter   
3)	System proceeds to **claim** list page      
Exceptions:  
2.	E-mail address entered is already in use for another account   
2.1.	Prompt to choose a different email address   
Qualities: N/A  
Includes: N/A  
Extends: N/A  
Notes: N/A  
Open Issues: N/A 

###Adding New
#####[adding-001]
#####[adding-002]
Use Case Name: NewExpenseItem <br>
Participating Actors: Claimaint <br>
Goal: Claimant creates a new expense item for a claim <br>
Trigger: Claimaint chooses Add Item from the Claim info page <br>
Precondition: The claimant has chosen a claim and is on the claim info page. <br>
Postcondition:The new expense item is added to the expense items of that particular claim. <br>
Basic Flow: <br>
1) System displays details of claim <br>
2) Claimaint selects add item<br>
3) System opens page with information about the new item <br>
4) Claimant fills in all or some of the information requested <br>
5) Claimant presses done <br>
6) System adds the item to the claim expense items and returns to claim info page <br>
Exceptions: <br>
2) Claim status is submitted or approved and edits are no longer allowed <br>
2.1)Toast shows up saying "no edits allowed" (stays on claim info page) <br>
Qualities: N/A <br>
Includes: N/A <br>
Extends: N/A <br>
Notes: N/A <br>
Open Issues: N/A <p>


###Editing
#####[editing-002]
Use Case Name: EditExpenseItem <br>
Participating Actors: Claimaint <br>
Goal: Claimant updates any fields associated with an item of a claim. <br>
Trigger:Claimant chooses the edit option from the expense item info page. <br>
Precondition: Claimant has chosen a claim and an item in that claim and is on the item info page <br>
Postcondition: The item's attributes have been updated to match the claimaints changes. <br>
Basic Flow: <br>
1) System displays details of expense item <br>
2) Claimaint selects "edit" <br>
3) System opens page with the current information about the item <br>
4) Claimant changes all or some of the item attributes <br>
5) Claimant presses done <br>
6) System updates the item and returns to the item info page <br>
Exceptions: <br>
2)Claim status is submitted or approved and edits are no longer allowed <br>
2.1)Toast shows up saying "no edits allowed" (stays on item info page) <br>
Qualities: N/A <br>
Includes: N/A <br>
Extends: N/A <br>
Notes: N/A <br>
Open Issues: N/A <br>

#####[editing-003]
>flagging

###Emailing a Claim
#####[emailing-001]
Use Case Name: EmailClaim  
Participating Actors: Claimant  
Goal: Claimant emails a claim   
Trigger: Claimant chooses the "email claim" option on the **Claim** page
Precondition: Claimant has navigated to the desired **Claim page**  
Postcondition: Claim gets emailed  
Basic Flow:   
1)      **Claimant** chooses the "email Claim" option.    
2)	System opens page with a blank field for the email address and subject, with an editable field filled out with the **Claim** information.    
3)	**Claimant** enters the email address and subject and clicks done    
4)	System sends email to the given email adress. System returns to **Claim Page**.       
Exceptions:  
3.	No account registered with that user name   
3.1.	Prompt to choose a different user name    
Qualities: N/A  
Includes: N/A  
Extends: N/A      
Notes: N/A  
Open Issues: N/A

###Submiting a Claim
#####[submit-claim-001]
Use Case Name: SubmitClaim  
Participating Actors: Claimant  
Goal: Claimant submits a claim   
Trigger: Claimant clicks the "submit claim" button on a claim page
Precondition: Claimant has navigated to the desired claim page
Postcondition: Claim gets submitted  
Basic Flow:   
1)      **Claimant** clicks "Submit Claim" Button.    
2)	System opens page with a blank field for the user name of the **Approver**    
3)	**Claimant** enters **Approver** user name and clicks enter    
4)	System adds **Claim** to **Approver**'s **Claims**. System changes **Claim** Status to "Submitted".       
Exceptions:  
3.	No account registered with that user name   
3.1.	Prompt to choose a different user name    
Qualities: N/A  
Includes: N/A  
Extends: N/A      
Notes: N/A  
Open Issues: N/A

###Approving a Claim
#####[approving-001]
Use Case Name: ApproveClaim  
Participating Actors: Approver  
Goal: Approving a claim   
Trigger: Approver clicks the "approve claim" button on a claim page
Precondition: Approver has navigated to the desired claim page
Postcondition: Claim gets Approved  
Basic Flow:   
1)      **Approver** clicks "Approve Claim" Button.    
2)	System opens a confirmation box.    
3)	**Approver** clicks confirm.     
4)	System returns **Claim** to **Claimant**'s **Claims**. System changes **Claim** Status to "Approved". System adds **Approver** user name to the list of approvers.         
Exceptions:  
3.	User Clicks cancel   
3.1.	System returns to **Claim Page**   
Qualities: N/A  
Includes: N/A  
Extends: N/A      
Notes: N/A  
Open Issues: N/A

#####[approving-002]
Use Case Name: ReturnClaim  
Participating Actors: Approver  
Goal: Returning a claim   
Trigger: Approver clicks the "return claim" button on a claim page
Precondition: Approver has navigated to the desired claim page
Postcondition: Claim gets Returned  
Basic Flow:   
1)      **Approver** clicks "Return Claim" Button.    
2)	System opens a confirmation box.    
3)	**Approver** clicks confirm.     
4)	System returns **Claim** to **Claimant**'s **Claims**. System changes **Claim** Status to "Returned". System adds **Approver** user name to the list of approvers.         
Exceptions:  
3.	User Clicks cancel   
3.1.	System returns to **Claim Page**   
Qualities: N/A  
Includes: N/A  
Extends: N/A      
Notes: N/A  
Open Issues: N/A


#####[approving-003]
Use Case Name: AddCommentClaim  
Participating Actors: Claimant  
Goal: Approver adds a comment   
Trigger: Approver clicks the "Add Comment" button on the **claim page**    
Precondition: Approver has navigated to the desired claim page
Postcondition: Claim gets a comment  
Basic Flow:   
1)      **Claimant** clicks "Add Comment" button on the **claim page**.    
2)	System opens page with a filled in field containing the **Approver**'s user name and an editable field containing any existing comments.    
3)	**Approver** modifies comments and clicks done.    
4)	System adds comment to **Claims**.       
Exceptions:  N/A     
Qualities: N/A  
Includes: N/A  
Extends: N/A      
Notes: N/A  
Open Issues: N/A
 
###Reviewing a claim

### Add Recipt Photo

##### [add-recipt-photo-001] Prompt user to pick an camera app
When clicking on the add photo button, a window pops up and ask user to select an exisiting camera app on the phone. 

##### [add-recipt-photo-002] Re-take photo
When clicking on the existing recipt photo, ask user if they want to re-take the photo. If the anwser is yes then promopt user to pick a camera app. 

##### [add-recipt-photo-003] ...
......

> The app is going to be divided into sections. 
> Each section contains multiple use cases. 
> Each use case has an id, a name and a description. The id is formatted as [the-name-of-the-section-xxx]

**NOTE: This is just a rough draft. Let me know what you guys think about this format**

### Deletions
##### [delete-001]
Use Case Name: DeleteClaim  
Participating Actors: Claimant  
Goal: Claimant removes a claim from the list of expense claims   
Trigger: Claimant chooses the delete claim option  
Precondition: Claimant selected a claim and changes are allowed to it  
Postcondition: Claim gets removed from list of expense claims  
Basic Flow:  
1)	System displays details of the claim  
2)	Claimant selects delete claim option  
3)	System prompts user if they want to delete the claim  
4)	Claimant confirms deletion  
5)	System removes the claim from the list of expense items and returns back to the list of expense claims  
Exceptions:  
4.	Claimant cancels deletion  
4.1.	Return to step 1  
Qualities: N/A  
Includes: N/A  
Extends: N/A  
Notes: N/A  
Open Issues: N/A  

#####[delete-002]
Use Case Name: DeleteExpenseItem  
Participating Actors: Claimant  
Goal: Claimant removes an expense item from a claim  
Trigger: Claimant chooses the delete expense item option  
Precondition: Claimant selected an expense item and changes are allowed to the claim it belongs to  
Postcondition: Expense item gets removed from the list of expense items of the claim it belongs to  
Basic Flow:  
1)	System displays details of the expense item  
2)	Claimant selects delete expense item option  
3)	System prompts user if they want to delete the expense item  
4)	Claimant confirms deletion  
5)	System removes the expense item from the list of expense items of the claim it belongs to and returns back to display of claim details  
Exceptions:   
4.	Claimant cancels deletion  
4.1.	Return to step 1  
Qualities: N/A  
Includes: N/A  
Extends: N/A  
Notes: N/A  
Open Issues: N/A  