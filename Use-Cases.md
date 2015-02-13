##Use Case List

###Logging In<br>
#####[login-001]<br>
Use Case Name: Login <br>
Participating Actors: Claimant  <br>
Goal: Claimant logs in to previously created account   <br>
Trigger: Claimant opens the app  <br>
Precondition: N/A  <br>
Postcondition: The Claimant object is available to other use cases  <br>
Basic Flow:  <br>
1)	System displays a prompt for the user name   <br>
2)	User enters user name   <br>
3)      System displys the number of claims awaiting to be approved and waits for user to choose to manage their own claims, or to go approve waiting claims.  <br>
4)      User chooses to be a **Claimant** or an **Approver**.  <br>
5)	System retrieves the **Claims** associated to the **Claimant** if they choose to manage their own claims, otherwise System retrieves the **Claims** associated to the **Approver**. System displays summary info of **Claims**.  <br>
Exceptions:  <br>
2.	No account registered with that user name   <br>
2.1.	Prompt to choose a different user name or create a new account   <br>

#####[login-002]
Use Case Name: AddAccount  <br>
Participating Actors: Claimant  <br>
Goal: Claimant creates a new account   <br>
Trigger: Claimant clicks the "create account" button  <br>
Precondition: None <br>
Postcondition: New Claimant account gets created  <br>
Basic Flow:  <br>
1)	System opens page with blank field for username    <br>
2)	**Claimant** enters email account and clicks enter  <br> 
3)	System proceeds to **claim** list page      <br>
Exceptions:  <br>
2.	E-mail address entered is already in use for another account   <br>
2.1.	Prompt to choose a different email address   <br>

###Adding
#####[adding-001]
Use Case Name: NewClaim <br>
Participating Actors: Claimant <br>
Goal: Claimant creates a new claim <br>
Trigger: Claimaint chooses Add claim from the Claim page <br>
Precondition: None <br>
Postcondition: The new claim is added to the list of claims on the claim page. <br>
Basic Flow: <br>
1) System displays details of claims already created <br>
2) Claimaint selects add claim<br>
3) System opens page with information about the new claim to fill in <br>
4) Claimant fills in all or some of the information requested <br>
5) Claimant presses done <br>
6) System adds the claim to the list of claims and returns to claim page <br>
Exceptions: <br>
2. Vital claim information missing<br>
2.1.Toast shows up saying "missing information" (stays on add claim page) <br>
Qualities: N/A <br>
Includes: N/A <br>
Extends: N/A <br>
Notes: N/A <br>
Open Issues: N/A <p>

#####[US04.01.01] - As a claimant, I want to make one or more expense items for an expense claim, each of which has a date the expense was incurred, a category, a textual description, amount spent, and unit of currency.  
Use Case Name: NewExpenseItem <br>
Participating Actors: Claimaint <br>
Goal: Claimant creates a new expense item for a claim <br>
Trigger: Claimaint chooses Add Item from the Claim page <br>
Precondition: The claimant has chosen a claim and is on the claim page. <br>
Postcondition:The new expense item is added to the expense items of that particular claim. <br>
Basic Flow: <br>
1) System displays details of claim <br>
2) Claimaint selects add item<br>
3) System opens page with information about the new item to fill in <br>
4) Claimant fills in all or some of the information requested <br>
5) Claimant presses done <br>
6) System adds the item to the claim's expense items and returns to claim info page <br>
Exceptions: <br>
2) Claim status is submitted or approved and edits are no longer allowed <br>
2.1)Toast shows up saying "no edits allowed" (stays on claim info page) <br>
Qualities: N/A <br>
Includes: N/A <br>
Extends: N/A <br>
Notes: N/A <br>
Open Issues: N/A <p>

###Editing
#####[editing-001]
Use Case Name: EditClaim <br>
Participating Actors: Claimant <br>
Goal: Claimant updates any fields associated with a claim. <br>
Trigger:Claimant chooses the edit option from the claim page. <br>
Precondition: Claimant has chosen a claim and is on the claim page <br>
Postcondition: The claim's attributes have been updated to match the claimaints changes. <br>
Basic Flow: <br>
1) System displays details of all claims <br>
2) Claimaint selects "edit" on certain claim<br>
3) System opens edit page with the current information about the claim <br>
4) Claimant changes all or some of the claim attributes <br>
5) Claimant presses done <br>
6) System updates the claim and returns to the claim page <br>
Exceptions: <br>
2)Claim status is submitted or approved and edits are no longer allowed <br>
2.1)Toast shows up saying "no edits allowed" (stays on item info page) <br>
Qualities: N/A <br>
Includes: N/A <br>
Extends: N/A <br>
Notes: N/A <br>
Open Issues: N/A <br>

#####[US04.06.01] - As a claimant, I want to edit an expense item while changes are allowed.  
Use Case Name: EditExpenseItem <br>
Participating Actors: Claimaint <br>
Goal: Claimant updates any fields associated with an item of a claim. <br>
Trigger:Claimant chooses the edit option from the item page. <br>
Precondition: Claimant has chosen a claim and an item in that claim and is on the item page <br>
Postcondition: The expense item's attributes have been updated to match the claimaints changes. <br>
Basic Flow: <br>
1) System displays details of expense item <br>
2) Claimaint selects "edit" <br>
3) System opens edit page with the current information about the item <br>
4) Claimant changes all or some of the item attributes <br>
5) Claimant presses done <br>
6) System updates the item and returns to the item page <br>
Exceptions: <br>
2)Claim status is submitted or approved and edits are no longer allowed <br>
2.1)Toast shows up saying "no edits allowed" (stays on item info page) <br>
Qualities: N/A <br>
Includes: N/A <br>
Extends: N/A <br>
Notes: N/A <br>
Open Issues: N/A <br>

#####[editing-003]
>flagging/tagging?

###Emailing a Claim<br>
#####[emailing-001]<br>
Use Case Name: EmailClaim  <br>
Participating Actors: Claimant  <br>
Goal: Claimant emails a claim   <br>
Trigger: Claimant chooses the "email claim" option on the **Claim** page<br>
Precondition: Claimant has navigated to the desired **Claim page**  <br>
Postcondition: Claim gets emailed  <br>
Basic Flow:   <br>
1)      **Claimant** chooses the "email Claim" option.    <br>
2)	System opens page with a blank field for the email address and subject, with an editable field filled out with the **Claim** information.    <br>
3)	**Claimant** enters the email address and subject and clicks done   <br> 
4)	System sends email to the given email adress. System returns to **Claim Page**. <br>
Exceptions:  <br>
3.	No account registered with that user name   <br>
3.1.	Prompt to choose a different user name    <br>

###Submiting a Claim
#####[submit-claim-001]
Use Case Name: SubmitClaim  <br>
Participating Actors: Claimant  <br>
Goal: Claimant submits a claim   <br>
Trigger: Claimant clicks the "submit claim" button on a claim page<br>
Precondition: Claimant has navigated to the desired claim page<br>
Postcondition: Claim gets submitted  <br>
Basic Flow:  <br> 
1)      **Claimant** clicks "Submit Claim" Button.    <br>
2)	System opens page with a blank field for the user name of the **Approver**   <br> 
3)	**Claimant** enters **Approver** user name and clicks enter    <br>
4)	System adds **Claim** to **Approver**'s **Claims**. System changes **Claim** Status to "Submitted".       <br>
Exceptions:  <br>
3.	No account registered with that user name   <br>
3.1.	Prompt to choose a different user name    <br>

###Approving a Claim
#####[approving-001]
Use Case Name: ApproveClaim  <br>
Participating Actors: Approver  <br>
Goal: Approving a claim   <br>
Trigger: Approver clicks the "approve claim" button on a claim page<br>
Precondition: Approver has navigated to the desired claim page<br>
Postcondition: Claim gets Approved  <br>
Basic Flow:   <br>
1)      **Approver** clicks "Approve Claim" Button.    <br>
2)	System opens a confirmation box.    <br>
3)	**Approver** clicks confirm.     <br>
4)	System returns **Claim** to **Claimant**'s **Claims**. System changes **Claim** Status to "Approved". System adds **Approver** user name to the list of approvers.         <br>
Exceptions:  <br>
3.	User Clicks cancel   <br>
3.1.	System returns to **Claim Page**   <br>

#####[approving-002]<br>
Use Case Name: ReturnClaim<br>
Participating Actors: Approver<br>
Goal: Returning a claim <br>
Trigger: Approver clicks the "return claim" button on a claim page<br>
Precondition: Approver has navigated to the desired claim page<br>
Postcondition: Claim gets Returned<br>
Basic Flow:<br>
1)      **Approver** clicks "Return Claim" Button.<br> 
2)	System opens a confirmation box.<br>
3)	**Approver** clicks confirm.<br> 
4)	System returns **Claim** to **Claimant**'s **Claims**. System changes **Claim** Status to "Returned". System adds **Approver** user name to the list of approvers.<br>
Exceptions:<br>
3.	User Clicks cancel<br>
3.1.	System returns to **Claim Page**<br>

#####[approving-003]
Use Case Name: AddComment<br>
Participating Actors: Claimantbr>
Goal: Approver adds a comment<br>
Trigger: Approver clicks the "Add Comment" button on the **claim page**<br>
Precondition: Approver has navigated to the desired claim page<br>
Postcondition: Claim gets a comment<br>
Basic Flow:<br>
1)      **Claimant** clicks "Add Comment" button on the **claim page**. <br>
2)	System opens page with a filled in field containing the **Approver**'s user name and an editable field containing any existing comments.<br>
3)	**Approver** modifies comments and clicks done.<br>
4)	System adds comment to **Claims**.<br>
 
###Reviewing a claim
#####[reviewing-001]
Use Case Name: ReviewClaim  <br>
Participating Actors: Claimant  <br>
Goal: Claimant can read over approver comments   <br>
Trigger: Claimant clicks the "See Comment" option on the **claim page** menu <br>
Precondition: Claimant has navigated to the desired claim page<br>
Postcondition: N/A  <br>
Basic Flow:   <br>
1)      **Claimant** clicks the "See Comment" option on the **claim page** menu.    <br>
2)	System opens page with a filled in field containing the **Approver**'s comments, with  the approver's name on the bottom.    <br>

### Add Receipt Photo

##### [add-receipt-photo-001] Prompt user to pick an camera app
When clicking on the add photo button, a window pops up and ask user to select an exisiting camera app on the phone. 

##### [add-receipt-photo-002] Re-take photo
When clicking on the existing recipt photo, ask user if they want to re-take the photo. If the anwser is yes then prompt user to pick a camera app. 

##### [add-receipt-photo-003] ...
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

#####[US04.07.01] - As a claimant, I want to delete an expense item while changes are allowed.  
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