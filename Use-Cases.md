#Use Case List  
 [Expense Claims / Overall](#expense-claims--overall) | [Expense Claims / Listings](#expense-claims---listings)   
 [Expense Claims / Tags](#expense-claims--tags) | [Expense Items / Overall](#expense-items--overall)   
 [Expense Items / Listing](#expense-items--listing) | [Expense Items / Receipts](#expense-items--receipts)   
 [Expense Claims / Statuses](#expense-claims--statuses) | [Expense Claims / Approval](#expense-claims--approval)   
 [Expense Claims / Offline](#expense-claims--offline) | [Geolocation](#geolocation) | [Other](#other)     
###Expense Claims / Overall  
#####[US01.01.01,US01.02.01]   
**Use Case Name**: NewClaim  
**Participating Actors**: Claimant  
**Goal**: Claimant creates a new claim  
**Trigger**: Claimaint presses 'Add claim' button from the ClaimList page  
**Precondition**: Claimant successfully logged in  
**Postcondition**: The new claim is added to the list of claims on the claim page.  
**Basic Flow**:  
1. System displays details of claims already created (claim page)  
2. Claimaint selects add claim  
3. System opens page with information about the new claim to fill in  
4. Claimant fills in all required information and any extra information (including destinations in a separate tab)  
5. Claimant presses done  
6. System adds the claim to the list of claims and returns to claim page  
**Exceptions**:  
2.Vital claim information missing  
2.1.Toast shows up saying "incomplete fields" (stays on add claim page)  
4. End date is before start date  
4.1. User not allowed to add claim, and toasts "end date needs to be after start date"  

#####[US01.03.01]  
**Use Case Name**: ViewClaim  
**Participating Actors**: Claimant  
**Goal**: Claimant views fields associated with a claim.  
**Trigger**:Claimant chooses a claim from the claim list page.  
**Precondition**: Claimant has existing claims, and has chosen one  
**Postcondition**: The claim's attributes appear on the screen  
**Basic Flow**:  
1. Claimant is on the claim list page  
2. Claimant clicks the claim they want to view  
3. System sends claimant to the claim page  
4. Claimaint views the details of the claim  
**Exceptions**:  
3. Some claim information is missing because it was not filled out  
3.1. System does not show that information  

#####[US01.04.01]  
**Use Case Name**: EditClaim  
**Participating Actors**: Claimant  
**Goal**: Claimant updates any fields associated with a claim  
**Trigger**:Claimant chooses the edit option from the claim page menu  
**Precondition**: Claimant has chosen a claim, is on the claim page, and editing is allowed  
**Postcondition**: The claim's attributes have been updated to match the claimaints changes  
**Basic Flow**:  
1. System displays details of all claims  
2. Claimaint selects "edit" on a claim from the claim page menu  
3. System opens edit page with the current information about the claim  
4. Claimant changes all or some of the claim attributes  
5. Claimant presses done  
6. System updates the claim and returns to the claim page  
**Exceptions**:  
2. Claim is not editable  
2.1. Toast tells user that the claim is not editable  

#####[US01.05.01]  
**Use Case Name**: DeleteClaim  
**Participating Actors**: Claimant  
**Goal**: Claimant removes a claim from the list of expense claims   
**Trigger**: Claimant chooses the delete claim option  
**Precondition**: Claimant selected a claim and changes are allowed to it  
**Postcondition**: Claim gets removed from list of expense claims  
**Basic Flow**:  
1.System displays details of the claim  
2.Claimant selects delete claim option in the menu   
3.System prompts user if they want to delete the claim  
4.Claimant confirms deletion  
5.System removes the claim from the list of expense items and returns back to the list of expense claims  
**Exceptions**:  
4.Claimant cancels deletion  
4.1.	Return to step 1  

#####[US01.06.01]  
**Use Case Name**: SaveClaim  
**Participating Actors**: Claimant  
**Goal**: Claimant saves a claim  
**Trigger**: Claimant chooses the "save claim" option on the Claim page  
**Precondition**: Claimant has navigated to the desired Claim page  
**Postcondition**: Claim gets saved  
**Basic Flow**:  
1. Claimant chooses the "save Claim" option.  
2. System stores data in a file to be saved for later  
3. Claimant is taken back to the claim list page   
**Exceptions**:  
3.Not all required information filled out  
3.1.	Prompt them to fill the rest out  
#####[US01.07.01]  
**Use Case Name**: AttachGeolocationToDestination  
**Participating Actors**: Claimant  
**Goal**: Successfully attach a geolocation to a destination  
**Trigger**: User presses the add button for a destination  
**Precondition**: User is adding a claim, on the destinations tab  with a destinations filled out  
**Postcondition**: A geolocation is associated to a destination  
**Basic Flow**:  
1. Add button is pressed  
2. System asks user if they want to include a geolocation by remote location or their home location   
3. User selects geolocation by map (remote) or system automatically takes the home location (home)  
###Expense Claims  / Listings  
#####[US02.01.01]  
**Use Case Name**: ListClaim  
**Participating Actors**: Claimant  
**Goal**: Claimant can view list of all claims  
**Trigger**: Claimant is on claim list page  
**Precondition**: Claims must exist  
**Postcondition**:  Claims are viewable  
**Basic Flow**:  
1. System display shows the list of claims, along with their attributes 

#####[US02.02.01]  
**Use Case Name**: SortClaims  
**Participating Actors**: Claimant  
**Goal**: ClaimList will be organized by start date  
**Trigger**: Claimant is on claim list page   
**Precondition**: There are at least 2 claims in the claim list  
**Postcondition**:  Claims are sorted by start date  
**Basic Flow**:  
1. New claim created (save claim pressed)  
2. System checks existing claims by start date  
3. System adds new claim to appropriate place in claims  
**Exceptions**:  
2.Only one claim  
2.1 Do not need to sort  
2. There are claims with the same date  
2.1. The order of these claims are sorted by which one was entered first  

#####[US02.03.01]   
**Use Case Name**: ClaimColour  
**Participating Actors**: Claimant  
**Goal**: All created claims have a colour and picture implying their distance from their home location     
**Trigger**: User is on claim list page     
**Precondition**: User has created claims, and has a home location  
**Postcondition**:  Claims display a colour and picture related to their distance  
**Basic Flow**:  
1.  User is on claim list page  
2. System displays each claim with a colour and image related to their distance from the user's home location   

###Expense Claims / Tags
#####[US03.01.01]  
**Use Case Name**: Adding Tag  
**Participating Actors**: Claimant  
**Goal**: Claimant creates tags to categorize claim  
**Trigger**: Claimant clicks the tag field    
**Precondition**: Claim Existing/In Creation process  
**Postcondition**:  Tags are visible on display and can be used for filter  
**Basic Flow**:  
1. Claimant clicks the tag field  
1. System shows the list of available tags, so that the user can select one/none/many from that list or create a new one    
2. User chooses or doesn't choose Tag(s), then presses done.  
3.System returns to Add/Edit Claim page.  

#####[US03.02.01]
**Use Case Name**: Customizing Tags  
**Participating Actors**: Claimant  
**Goal**: Claimant edits available tags  
**Trigger**: Claimant presses manage tags  
**Precondition**: Existing claim/ claim creation in progress/ exits at least 1 tag 
**Postcondition** The tags have been successfully added/deleted/edited 
**Basic Flow**:  
1. System prompts user with all existing tags 
2. User can:  
&nbsp;&nbsp;&nbsp;a. delete tag   
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;i. User long clicks tag  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;ii.	System prompts user confirmation  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;iii. User confirms deletion   
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;iv.	System deletes tag from system and removes it from any claims that had it    
&nbsp;&nbsp;&nbsp;b.edit tag   
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;i.	User clicks tag from list of tags    
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;ii.	System shows user tag details  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;iii. User makes changes and presses edit    
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;iv.	System applies changes/updates tag  
&nbsp;&nbsp;&nbsp;c.add tag  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;i. User fills in the tag and presses add  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;ii. System creates tag      
3.System refreshes and updates the tag list   
**Exceptions**:  
2.c.ii. Tag already exists:  
2.c.ii.a.1. Does not let user create the tag 
2.c.ii.a.2. System stays on manage tags page  
 

#####[US03.03.01]
**Use Case name**: Filter claim  
**Participating Actors**: Claimant    
**Goal**: Filter claims by tag    
**Trigger**: Claimant clicks on the search field  
**Precondition**: Claim exists with tag(s) and Claimant has navigated to the Claim List Page    
**Postcondition**: Only claims with one or more of the tags searched is in view  
**Basic flow**:    
1. Claimant clicks on the search field  
2. System displays a list of tags for the User to choose from  
3. User can select one or more tags from the list  
4. System updates view    

###Expense Items / Overall
#####[US04.01.01]  
**Use Case Name**: NewExpenseItem   
**Participating Actors**: Claimant   
**Goal**: Claimant creates a new expense item for a claim   
**Trigger**: Claimant chooses Add Expense Item from the Claim info page  
**Precondition**: The claimant has chosen a claim and is on the claim info page.   
**Postcondition**:The new expense item is added to the expense items of that particular claim.   
**Basic Flow**:  
1. System displays details of claim  
2. Claimant selects add expense item  
3. System opens page with information about the new item to fill in  
4. Claimant fills in all required information and all or some of the optional information requested  
5. Claimant presses done   
6. System adds the item to the claim's expense items and returns to claim info page  

**Exceptions**:   
2.Claim status is submitted or approved and edits are no longer allowed  
2.1. Toast shows up saying "no edits allowed" (stays on claim info page)   

#####[US04.02.01]  
**Use Case Name**: ExpenseItemCategorySelection  
**Participating Actors**: Claimant   
**Goal**: Claimant is able to successfully choose from air fare, ground transport, vehicle rental, private automobile, fuel, parking, registration, accommodation, meal, or supplies as the expense item category when creating/editing an expense item  
**Trigger**: Claimant selects the category option for an expense item  
**Precondition**:  The clamant is currently creating/editing a valid expense item on the new expense item/edit expense item page  
**Postcondition**: The category of the expense item is now the category that the claimant selected from the possible choices  
**Basic Flow**:   
1. claimant selects the category option  
2. system prompts claimant to choose a category from a spinner  
3. claimant selects category  
4. system shows the selected category in the view for category  
**Exceptions**:   
3.claimant does not choose anything from the spinner  
3.1 system stops showing spinner  
3.2 category view does not change from what it was previously  

#####[US04.03.01]  
**Use Case Name**: ExpenseItemCurrencySelection  
**Participating Actors**: Claimant   
**Goal**: Claimant is able to successfully choose from CAD, USD, EUR, GBP, CHF, JPY, CNY as the expense item currency when creating/editing an expense item  
**Trigger**: Claimant selects the currency option for an expense item  
**Precondition**:  The claimant is currently creating/editing a valid expense item on the new expense item/edit expense item page  
**Postcondition**: The currency of the expense item is now the currency that the claimant selected from the possible choices  
**Basic Flow**:   
1. claimant selects the currency option  
2. system prompts claimant to choose a currency from a spinner  
3. claimant selects currency  
4. system shows the selected currency in the view for currency  
**Exceptions**:   
3.) claimant does not choose anything from the spinner  
3.1) system stops showing spinner  
3.2) currency view does not change from what it was previously  

#####[US04.04.01]  
**Use Case Name**: ExpenseItemFlag  
**Participating Actors**: Claimant   
**Goal**: Claimant flags an expense item as incomplete  
**Trigger**: Claimant presses the flag button on the item page or on the add/edit expense item page  
**Precondition**: Claimant has selected an expense item from a claim and is viewing the item page, or adding/editing an expense item    
**Postcondition**: The expense item has a flag  
**Basic Flow**:   
1. Claimant presses the flag button  
2. System updates flag to pressed position - item is flagged (flag is now red)  
**Exceptions**:   
2) flag is already in pressed position  
2.1) system updates item to unflagged instead of flagged (flag no longer shows)    

#####[US04.05.01]  
**Use Case Name**: ExpenseItemView    
**Participating Actors**: Claimant     
**Goal**: Claimant can see the details of an expense item  
**Trigger**: Claimant presses the expense item in the expense items for a claim  
**Precondition**: Claimant has selected a claim and is viewing the claim page  
**Postcondition**: N/A  
**Basic Flow**:   
1. System goes to item page after trigger   
2. System has the information of an expense item listed on that page  

#####[US04.06.01]     
**Use Case Name**: EditExpenseItem  
**Participating Actors**: Claimant   
**Goal**: Claimant updates any fields associated with an item of a claim.   
**Trigger**:Claimant chooses the edit option from the item page.  
**Precondition**: Claimant has chosen a claim and an item in that claim and is on the item page   
**Postcondition**: The expense item's attributes have been updated to match the claimants changes.   
**Basic Flow**:  
1. System displays details of expense item   
2. Claimant selects "edit"   
3. System opens edit page with the current information about the item   
4. Claimant changes all or some of the item attributes   
5. Claimant presses done   
6. System updates the item and returns to the item page   
**Exceptions**:  
2)Claim status is submitted or approved and edits are no longer allowed  
2.1)Toast shows up saying "no edits allowed" (stays on item info page)  

#####[US04.07.01]  
**Use Case Name**: DeleteExpenseItem  
**Participating Actors**: Claimant  
**Goal**: Claimant removes an expense item from a claim  
**Trigger**: Claimant chooses the delete expense item option  
**Precondition**: Claimant selected an expense item and changes are allowed to the claim it belongs to  
**Postcondition**: Expense item gets removed from the list of expense items of the claim it belongs to  
**Basic Flow**:  
1.	System displays details of the expense item  
2.	Claimant presses delete expense item option  
3.	System prompts user if they want to delete the expense item  
4.	Claimant confirms deletion  
5.	System removes the expense item from the list of expense items of the claim it belongs to and returns back to display of claim details  
**Exceptions**:   
4.Claimant cancels deletion  
4.1. Return to step 1  

#####[US04.08.01]  
Manually test this - https://eclass.srv.ualberta.ca/mod/forum/discuss.php?d=463550  
-->press claim from the list of claims, press add expense item.   
**Use Case Name**: ExpenseItemMinimalNavigation   
**Participating Actors**: Claimant   
**Goal**: Claimant enters an expense item in minimal (2-4) pages  
**Trigger**: Claimant wants to add an item to a claim  
**Precondition**: Claimant has logged in an is on claims page  
**Postcondition**: Claimant has reached add an expense item in minimal pages  
**Basic Flow**:     
1. System shows the claims page  
2. Claimant selects the claim the expense item is to be added to  
3. System shows claim info page  
4. Claimant presses new expense item  
**Exceptions**:  
4. An expense item cannot be added to the claim because of the claim's status  
4.1. Toast pops up saying claim is not editable  
4.1.2. System stays on claim info page  

#####[US04.09.01]  
**Use Case Name**: GeolocationOnExpenseItem  
**Participating Actors**: Claimant  
**Goal**:  Attach a geolocation on an expense item  
**Trigger**: Claimant selects include geolocation when adding/editing an expense item  
**Precondition**: Claimant is on an editable expense item in a claim  
**Postcondition**: A geolocation is added to an expense item  
**Basic Flow**:  
1. Once user selects include geolocation, system asks if claimant wants to include a remote location or home location  
2. Claimant selects a remote/home location  
3. Claimant finishes adding/editing the expense item and the geolocation is now included with the expense item  
**Exceptions**:  
1. The expense item's claim is not editable
1.1. Toast displays that claim is not editable  
###Expense Items / Listing  
#####[US05.01.01]  
**Use Case Name**: ViewExpenseItems   
**Participating Actors**: Claimant   
**Goal**: Claimant can see the list of expense items associated with a claim  
**Trigger**: Claimant presses a claim in the list of claims  
**Precondition**: At least one claim must exist.  
**Postcondition**: Claimant can see the expense items on the claim info page.  
**Basic Flow**:    
1. Claimant selects a claim from their list of claims  
2. System displays the claim info page, including the list of all items associated to that claim, and the appropriate image for each expense item   
**Exceptions**:  
2. There are no items in the selected claim  
2.1. The claim info page shows an empty list  

###Expense Items / Receipts
#####[US06.01.01]  
**Use Case Name**: Taking photograph of a receipt  
**Participating Actors**: Claimant  
**Goal**: Being able to save the photo of the receipt for every expense item  
**Trigger**: Claimant presses an empty imageButton while adding/editing an expense item    
**Precondition**: Claimant is adding/editing an expense item   
**Postcondition**: A photo of the receipt is taken, and shown inside the expense item page  
**Basic Flow**:  
1. User click on an empty ImageButton.  
2. User is asked to select a camera app  
3. User takes a photo using the selected camera app  
4. User click accept, and the photo shows up on the add/edit expense item page with the include photo checkbox selected   
5. User finishes adding/editing expense item
**Exceptions**:  
4.No image is returned from the camera app  
4.1 System returns to add/edit expense item page  

#####[US06.02.01]  
**Use Case Name**: Viewing photograph of a receipt  
**Participating Actors**: Claimant  
**Goal**: Being able to view the photo of the receipt for every expense item  
**Trigger**: Claimaint presses a imageButton "loaded" with a receipt photo inside expense item page  
**Precondition**: Claimant is viewing an expense item, and there is already a photo added under the current expense item  
**Postcondition**: A maximized receipt photo is shown on the screen   
**Basic Flow**:
1. User clicks on an ImageButton loaded with an existing receipt photo  
2. User is sent to another activity, and a maximized receipt photo is shown on the screen   

#####[US06.03.01]  
**Use Case Name**: Retaking photograph of a receipt  
**Participating Actors**: Claimant  
**Goal**: be able to retake the photo of the receipt   
**Trigger**: Claimant presses the photo button while adding/editing an expense item
**Precondition**: Claimant is adding/editing an expense item, and there is already a photo added under the current expense item  
**Postcondition**: The exisiting photo is removed. Re-assign the ImageButton's onclick listener from viewing photo to taking photo  
**Basic Flow**:
1. User clicks on image  
2. User is taken to camera app and takes new picture  
3. The existing photo is deleted and the new one takes its place  
4. User finishes adding/editing expense item  

#####[US06.04.01]  
**Use Case Name**: Limiting image file size  
**Participating Actors**: None   
**Goal**: Ensure the size of the receipt photo is controlled under an reasonable size     
**Trigger**: When a photo is returned from the camera     
**Precondition**: A photo is taken with the camera    
**Postcondition**: Accept the photo if it's size is under 65536 bytes otherwise reject the photo and display an error message  
**Basic Flow**:  
1. User clicks accept photo inside camera app  
2. Check photo size  
3. Delete the photo and show error message if the photo's size is over 65536 bytes  
**Exceptions**:  
1.No image is returned from the camera app (a null point) 

###Expense Claims / Statuses
#####[US07.01.01]  
**Use Case Name**: SubmitStatus  
**Participating Actors**: Claimant   
**Goal**: Claimant submits a claim  
**Trigger**: Claimant chooses the submit claim option  
**Precondition**: Claimant has selected a claim (not in submitted status) and is viewing the claim page  
**Postcondition**: Selected claim's status is set to "Submitted"   
**Basic Flow**:    
1. System displays details of the claim  
2. Claimant selects the submit claim option  
3. System updates the claim in the list of expense items and returns back to the list of expense claims, and adds claim to an approver's claim list.

#####[US07.02.01]  
**Use Case Name**: IncompleteClaimPrompt  
**Participating Actors**: Claimant   
**Goal**: Claimaint submits a claim  
**Trigger**: Claimaint chooses the submit claim option  
**Precondition**: Claimaint has selected a claim (not in "Submitted" or "Approved" status) and is viewing the claim page with some of the field values missing  
**Postcondition**: Prompt is shown  
**Basic Flow**:    
1. System displays details of the claim with missing field values  
2. Claimant selects the submit option  
3. System prompts Claimant that there are missing field values  

#####[US07.03.01]  
**Use Case Name**: ReturnedStatus  
**Participating Actors**: Claimant   
**Goal**: Claimaint edits a returned claim  
**Trigger**: Claimaint selects edit option   
**Precondition**: Claimaint is viewing the claim page, and selected claim is in "Returned" status  
**Postcondition**: Selected claim is updated  
**Basic Flow**:    
1. System displays details of the claim  
2. Claimant edits field values and selects save option  
3. System updates the claim in the list of expense items and returns back to the list of expense claims   

#####[US07.04.01]  
**Use Case Name**: ApprovedStatus  
**Participating Actors**: Approver   
**Goal**: Claimant views a approved claim which he can't edit    
**Trigger**: Claimaint selects edit option  
**Precondition**: Claimaint is viewing the claim page and selected claim is in "Approved" status  
**Postcondition**: N/A  
**Basic Flow**:    
1. System displays details of the claim  
2. Claimant tries to select edit option  
3. System prompts user that editing is unavailable   

#####[US07.05.01]  
**Use Case Name**: ApproverComments  
**Participating Actors**: Claimant   
**Goal**: Claimaint views the approver and their comments of a claim in "Approved" status  
**Trigger**: Claimaint selects the see comments option  
**Precondition**: Claimaint is viewing the claim page and selected claim is in "Approved" status  
**Postcondition**: Claim approver and their comments are obtained  
**Basic Flow**:    
1. System displays details of the claim  
2. Claimant selects the see comments option  on the claim page menu   
3. System outputs approver info and comment of the Claimant   

###Expense Claims / Approval  
#####[US08.01.01, US08.02.01, US08.04.01]
**Use Case Name**: OpenApprovingClaim<br>
**Participating Actors**: Approver <br>
**Goal**: Approver open a claim page<br>
**Trigger**: Approver clicks on a Claim from the Claim List<br>
**Precondition**: Approver has chosen to view the Approver's Claims <br>
**Postcondition**: System opens Claim page <br>
**Basic Flow**:<br>
1.      Claimant clicks a Claim from the Claim Page <br>
2.	System opens Claim page with a filled in fields containing the Claim's summary information, including the claimant name, the starting date of travel, the destination(s) of travel, the claim status, total currency amounts, and any approver name, as well as a list of expense items sorted in order of entry, showing for each expense item: the date, the category, the description, amount, currency, and the prescence of a receipt.<br>

#####[US08.03.01]        
**Use Case Name**: OpenApprovingItem<br>
**Participating Actors**: Approver<br>
**Goal**: Approver open an Item page<br>
**Trigger**: Approver clicks on a Item from the Claim Page<br>
**Precondition**: Approver has chosen to view the Approver's Claims and has a chosen a claim to from the claim list <br>
**Postcondition**: System opens Item Page <br>
**Basic Flow**:<br>
1.      Claimant clicks a Claim from the Claim Page <br>
2.	System opens Claim page with a filled in fields containing the Claim's summary information, including the claimant name, the starting date of travel, the destination(s) of travel, the claim status, total currency amounts, and any approver name.<br>

#####[US08.05.01]
    //for US08.05.01 test case - see US06.02.01 test case
**Use Case Name**: OpenPhotoItem  <br>
**Participating Actors**: Approver  <br>
**Goal**: Approver opens photo <br>
**Trigger**: Approver clicks on a Item from the Claim Page<br>
**Precondition**: Approver has chosen to view the Approver's Claims and has a chosen a claim to from the claim list <br>
**Postcondition**: N/A <br>
**Basic Flow**:<br>
1.      Approver clicks a Item from the Claim Page <br>
2.	    System opens Item Page with all the summary info of the expense item.<br>
3.      Approver click on the photo. <br>
4.      System opens page with the enlarged photo.

#####[US08.06.01]  
**Use Case Name**: AddComment<br>
**Participating Actors**: Claimant<br>
**Goal**: Approver adds a comment<br>
**Trigger**: Approver clicks the "Add Comment" button on the claim page<br>
**Precondition**: Approver has navigated to the desired claim page<br>
**Postcondition**: Claim gets a comment<br>
**Basic Flow**:<br>
1.      Claimant clicks "Add Comment" button on the claim page. <br>
2.	System opens page with a filled in field containing the Approver's user name and an editable field containing any existing comments.<br>
3.	Approver modifies comments and clicks done.<br>
4.	System adds comment to Claim.<br>

#####[US08.07.01]  
**Use Case Name**: ReturnClaim<br>
**Participating Actors**: Approver<br>
**Goal**: Returning a claim <br>
**Trigger**: Approver clicks the "return claim" button on a claim page<br>
**Precondition**: Approver has navigated to the desired claim page<br>
**Postcondition**: Claim gets Returned<br>
**Basic Flow**:<br>
1.  Approver clicks "Return Claim" Button.<br> 
2.	System opens a confirmation box.<br>
3.	Approver clicks confirm.<br> 
4.	System returns Claim to Claimant's Claims. System changes Claim Status to "Returned". System adds Approver user name to the list of approvers.<br>
**Exceptions**:<br>
1.Approver is also Claimant <br>
1.1     Error Message, cannot approve own claim <br>
1.2     System returns to Claim Page
3.User Clicks cancel<br>
3.1.	System returns to Claim Page<br>

#####[US08.08.01,US08.09.01]   
**Use Case Name**: ApproveClaim  <br>
**Participating Actors**: Approver  <br>
**Goal**: Approving a claim   <br>
**Trigger**: Approver clicks the "approve claim" button on a claim page<br>
**Precondition**: Approver has navigated to the desired claim page and Approver is not the Claimant<br>
**Postcondition**: Claim gets Approved  <br>
**Basic Flow**:   <br>
1.      Approver clicks "Approve Claim" Button.    <br>
2.	System opens a confirmation box.    <br>
3.	Approver clicks confirm.     <br>
4.	System returns Claim to Claimant's Claims. System changes Claim Status to "Approved". System adds Approver user name to the list of approvers.         <br>

**Exceptions**:  <br>
3.User Clicks cancel   <br>
3.1.	System returns to Claim Page   <br>

###Expense Claims / Offline
#####[US09.01.01]
**Use Case Name**: OfflineClaim  <br>
**Participating Actors**: Claimaint  <br>
**Goal**: Making offline claims <br>
**Trigger**: The claimant has no internet connection and chooses the option to work offline<br>
**Precondition**: Claimant has no internet<br>
**Postcondition**: Expense/item is saved locally and will be uploaded automatically after getting an internet connection. <br>
**Basic Flow**:   <br>
1.      Claimant clicks offline mode button.    <br>
2.	System toasts confirmation.    <br>
3.	Claimant clicks online mode button.     <br>
4.	System saves the information updated when connection back up         <br>

**Exceptions**:  <br>
1. Claimant has internet connection <br>
1.1     Toast cannot go to offline mode<br>	

###Geolocation
#####[US10.01.01]   
**Use Case Name**: setHomeGeolocation  
**Participating Actors**: Claimant  
**Goal**: Claimant is able to set a home geolocation in the app.  
**Trigger**:   
**Precondition**:   
**Postcondition**:   
**Basic Flow**: <br>
1. 
**Exceptions**:  
#####[US10.02.01]  
**Use Case Name**: SpecifyGeolocation  
**Participating Actors**: Claimant  
**Goal**: Claimant is able to specify a geolocation either by GPS or by manually using a map.  
**Trigger**:  
**Precondition**:  
**Postcondition**:  
**Basic Flow**: <br>
1.  
**Exceptions**:  
#####[US10.03.01]  
**Use Case Name**: ViewGeolocations  
**Participating Actors**: Claimant  
**Goal**: 
**Trigger**: 
**Precondition**: 
**Postcondition**: 
**Basic Flow**: <br>
1. 
**Exceptions**: 
###Other  

####Login
#####[DC01.01]<br>
**Use Case Name**: Login <br>
**Participating Actors**: Claimant  <br>
**Goal**: Claimant logs in to previously created account   <br>
**Trigger**: Claimant opens the app  <br>
**Precondition**: Program is opened  <br>
**Postcondition**: The Claimant object is available to other use cases  <br>
**Basic Flow**:  <br>
1. System displays a prompt for the user name and password  <br>
2.	User enters user name, and then password, and presses the 'login' button<br>
3.      System displys the user's claimlist by default <br>
4.      User chooses to view their claim list or their approver claim list <br>
5. System retrieves the Claims associated to the Claimant if they choose to manage their own claims, otherwise System retrieves the Claims associated to the Approver. System displays summary info of Claims.  <br>

**Exceptions**: <br>
2.No account registered with that user name   <br>
2.1.	Prompt to choose a different user name or create a new account   <br>

#####[DC01.02]  
**Use Case Name**: AddAccount  <br>
**Participating Actors**: Claimant  <br>
**Goal**: Claimant creates a new account   <br>
**Trigger**: Claimant clicks the 'create new account' button  <br>
**Precondition**: Claimant has opened the app, and wants to make a new account <br>
**Postcondition**: New Claimant account gets created  <br>
**Basic Flow**:  <br>
1.	System opens page with blank field for username and password  <br>
2.	Claimant enters a username enters a password. Then presses the 'Done' button  <br> 
3.	System proceeds to claim list page  <br>

**Exceptions**:  <br>
2.username entered is already in use for another account   <br>
2.1.Prompt to choose a different email address   <br>

####Email Claim
#####[DC02-001]<br>
**Use Case Name**: EmailClaim  <br>
**Participating Actors**: Claimant  <br>
**Goal**: Claimant emails a claim   <br>
**Trigger**: Claimant chooses the "email claim" option on the Claim page<br>
**Precondition**: Claimant has navigated to the desired Claim page  <br>
**Postcondition**: Claim gets emailed  <br>
**Basic Flow**:   <br>
1.      Claimant chooses the "email Claim" option.    <br>
2.	System opens page with a blank field for the email address and subject, with an editable field filled out with the Claim information.    <br>
3.	Claimant enters the email address and subject and clicks done   <br> 
4.	System sends email to the given email adress. System returns to Claim Page. <br>

**Exceptions**:  <br>
3.No account registered with that user name   <br>
3.1.	Prompt to choose a different user name    <br>