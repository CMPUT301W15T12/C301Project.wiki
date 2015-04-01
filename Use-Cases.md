#Use Case List  
 [Expense Claims / Overall](#expense-claims--overall) | [Expense Claims / Listings](#expense-claims---listings)   
 [Expense Claims / Tags](#expense-claims--tags) | [Expense Items / Overall](#expense-items--overall)   
 [Expense Items / Listing](#expense-items--listing) | [Expense Items / Receipts](#expense-items--receipts)   
 [Expense Claims / Statuses](#expense-claims--statuses) | [Expense Claims / Approval](#expense-claims--approval)   
 [Expense Claims / Offline](#expense-claims--offline) | [Geolocation](#geolocation) | [Other](#other)     
###Expense Claims / Overall
#####[US01.01.01,US01.02.01]
	public void testCreatingClaim(){
		String name = "travel to Toronto";
		Date startDate = new GregorianCalendar().getTime(); //Default to now when no input is supplied
		Date endDate = new GregorianCalendar(2015,GregorianCalendar.MARCH,21).getTime();
		String description = "This is a fake claim";
		User user = new User("Jim");
		int id = 0;
		
		Claim claim = new Claim(name,  startDate, endDate, description,user,id);
		assertNotNull("Name not initialized", claim.getName());
		assertEquals("Name does not match",name,claim.getName());
		assertNotNull("Start Date not initialized", claim.getStartDate());
		assertEquals("Start Date not match",startDate,claim.getStartDate());
		assertNotNull("End Date not initialized", claim.getEndDate());
		assertEquals("End Date not match",endDate,claim.getEndDate());
		assertNotNull("Destination not initialized", claim.getDestination());
	}
**Use Case Name**: NewClaim <br>
**Participating Actors**: Claimant <br>
**Goal**: Claimant creates a new claim <br>
**Trigger**: Claimaint presses 'Add claim' button from the ClaimList page <br>
**Precondition**: Claimant successfully logged in <br>
**Postcondition**: The new claim is added to the list of claims on the claim page. <br>
**Basic Flow**: <br>
1. System displays details of claims already created (claim page)<br>
2. Claimaint selects add claim<br>
3. System opens page with information about the new claim to fill in <br>
4. Claimant fills in all required information and any extra information (including destinations in a separate tab) <br>
5. Claimant presses done <br>
6. System adds the claim to the list of claims and returns to claim page<br>
**Exceptions**: <br>
2.Vital claim information missing<br>
2.1.Toast shows up saying "incomplete fields" (stays on add claim page) <br>
4. End date is before start date  
4.1. User not allowed to add claim, and toasts "end date needs to be after start date"  

#####[US01.03.01]
	public void testViewClaim(){
		ClaimActivity activity = startClaimActivity();
		TextView viewName = (TextView) activity.findViewById(R.id.textViewName);
		ViewAsserts.assertOnScreen(activity.getWindow().getDecorView(), viewName);
		TextView viewStartDate = (TextView) activity.findViewById(R.id.textViewStartDate);
		ViewAsserts.assertOnScreen(activity.getWindow().getDecorView(), viewStartDate);
		TextView viewEndDate = (TextView) activity.findViewById(R.id.textViewEndDate);
		ViewAsserts.assertOnScreen(activity.getWindow().getDecorView(), viewEndDate);
	}
**Use Case Name**: ViewClaim <br>
**Participating Actors**: Claimant <br>
**Goal**: Claimant views fields associated with a claim. <br>
**Trigger**:Claimant chooses a claim from the claim list page. <br>
**Precondition**: Claimant has existing claims, and has chosen one <br>
**Postcondition**: The claim's attributes appear on the screen. <br>
**Basic Flow**: <br>
1. Claimant is on the claim list page <br>
2. Claimant clicks the claim they want to view <br>
3. System sends claimant to the claim page <br>
4. Claimaint views the details of the claim <br>  

**Exceptions**: <br>
3. Some claim information is missing because it was not filled out  
3.1. System does not show that information  

#####[US01.04.01]
	public void testEditClaim(){
		String oldName = "travel to Toronto";
		String newName = "travel to Calgary";
		Date startDate = new GregorianCalendar().getTime(); 
		Date endDate = new GregorianCalendar(2015,GregorianCalendar.MARCH,21).getTime();
		String description = "This is a fake claim";
		User user = new User("Jim");
		int id = 0;
		
		Claim claim = new Claim(oldName,  startDate, endDate, description,user,id);
		claim.setName(newName);
		assertEquals("Name is not updated", newName, claim.getName());
	}
**Use Case Name**: EditClaim <br>
**Participating Actors**: Claimant <br>
**Goal**: Claimant updates any fields associated with a claim. <br>
**Trigger**:Claimant chooses the edit option from the claim page menu. <br>
**Precondition**: Claimant has chosen a claim, is on the claim page, and editing is allowed <br>
**Postcondition**: The claim's attributes have been updated to match the claimaints changes. <br>
**Basic Flow**: <br>
1. System displays details of all claims <br>
2. Claimaint selects "edit" on a claim from the claim page menu <br>
3. System opens edit page with the current information about the claim <br>
4. Claimant changes all or some of the claim attributes <br>
5. Claimant presses done <br>
6. System updates the claim and returns to the claim page <br>

#####[US01.05.01]
    public void testdeleteClaim() {
        Date date1 = new Date();
        Date date2 = new Date();
        Claim claim = new Claim("name1", date1, date2, "description1", "Approved", "Megan");
        ClaimList claimList = ClaimListController.getClaims();
        ClaimList claimList = new ClaimList();
        claimList.add(claim);
        assertTrue("Claim was not added to claims list", claimList.size() > 0 && claimList.contains(claim));
        claimList.remove(claim);
        assertTrue("Claim was not removed from claims list", claimList.size() == 0 && !claimList.contains(claim));
    }
**Use Case Name**: DeleteClaim  
**Participating Actors**: Claimant  
**Goal**: Claimant removes a claim from the list of expense claims   
**Trigger**: Claimant chooses the delete claim option  
**Precondition**: Claimant selected a claim and changes are allowed to it  
**Postcondition**: Claim gets removed from list of expense claims  
**Basic Flow**:  
1.System displays details of the claim  
2.	Claimant selects delete claim option  
3.	System prompts user if they want to delete the claim  
4.	Claimant confirms deletion  
5.	System removes the claim from the list of expense items and returns back to the list of expense claims  

**Exceptions**:  
4.Claimant cancels deletion  
4.1.	Return to step 1  

#####[US01.06.01]
As a claimant, I want entered information to be remembered, so that I do not lose data.
**Use Case Name**: SaveClaim  <br>
**Participating Actors**: Claimant  <br>
**Goal**: Claimant saves a claim   <br>
**Trigger**: Claimant chooses the "save claim" option on the Claim page<br>
**Precondition**: Claimant has navigated to the desired Claim page  <br>
**Postcondition**: Claim gets saved  <br>
**Basic Flow**:   <br>
1.      Claimant chooses the "save Claim" option.    <br>
2.	System stores data in a file to be saved for later    <br>
3.	Claimant is taken back to the claim list page  <br> 

**Exceptions**:  <br>
3.Not all required information filled out  <br>
3.1.	Prompt them to fill the rest out    <br>
#####[US01.07.01]  

###Expense Claims  / Listings
#####[US02.01.01]
	public void testListClaims(){
		ClaimList claimList = new ClaimList();
		Date date1 = new Date();
		Date date2 = new Date();
		Claim claim = new Claim("name1",  date1, date2, "description1", "Approved", "Megan");
		claimList.add(claim);
	}
**Use Case Name**: ListClaim<br>
**Participating Actors**: Claimant  <br>
**Goal**: Claimant can view list of all claims  <br>
**Trigger**: Claimant is on claim list page  <br>
**Precondition**: Claims must exist <br>
**Postcondition**:  Claims are viewable <br> 
**Basic Flow**:  <br>
1. System display shows the list of claims, along with its' attributes <br>

#####[US02.02.01]
	public void testSorted() throws ParseException{
		String claimant = "Sarah";
		User user = new User(claimant);
		Date d1 = format.parse("01-02-1232");
		Date d2 = format.parse("01-02-2134");
		Claim claim1 = new Claim("c1", d1, d2, "Blah", "Submitted","Leah");
		Date d3 = format.parse("01-02-1233");
		Date d4 = format.parse("01-02-2134");
		Claim claim2 = new Claim("c1", d3, d4, "Blah", "Submitted","Leah");
		Date d5 = format.parse("01-02-1234");
		Date d6 = format.parse("01-02-2134");
		Claim claim3 = new Claim("c1", d5, d6, "Blah", "Submitted","Leah");
		ClaimList list = new ClaimList();
		list.add(claim3);
		list.add(claim1);
		list.add(claim2);
		user.setToClaim(list);
		user.getToClaim().sort();
		assertTrue("first item is claim 1",user.getToApprove().getClaims().get(0).equals(claim1));
		assertTrue("first item is claim 2",user.getToApprove().getClaims().get(1).equals(claim2));
		assertTrue("first item is claim 3",user.getToApprove().getClaims().get(2).equals(claim3));
	}
**Use Case Name**: SortClaims<br>
**Participating Actors**: Claimant  <br>
**Goal**: ClaimList will be organized by start date <br>
**Trigger**: There are at least 2 claims in the claim list  <br>
**Precondition**: There are at least 2 claims in the claim list  <br>
**Postcondition**:  Claims are sorted by start date <br>
**Basic Flow**:  <br>
1. New claim created (save claim pressed) <br>
2. System checks existing claims by start date <br>
3. System adds new claim to appropriate place in claims<br>
**Exceptions**:  <br>
2.Only one tag<br>
2.1 Do not need to sort<br>

#####[US02.03.01]  

###Expense Claims / Tags
#####[US03.01.01]
	public void testAddTag(){
		Claim claim = new Claim("hello", null, null, null, null, null);
		//Testing adding a tag.  assume redundancy check works.//tested below...
		Tags three = new Tags("test","testTag description");
		
		int test = activity.getTagList(claim).size();
		if (!activity.checkTag(claim,three)){
			activity.addTag(claim,three);
			assertTrue("check if something adds",activity.getTagList(claim).size()>0);
			assertTrue("add works too well. too many items added",activity.getTagList(claim).size() == 1);
			activity.addListTag(claim,three);
			assertTrue("check if something adds",activity.getTagListList().size()>0);
			
		}
		assertTrue("this tag is already in list",activity.getTagList(claim).size() == test);
	}
**Use Case Name**: Adding Tag  
**Participating Actors**: Claimant  
**Goal**: Claimant creats tags to categorize claim  
**Trigger**: Claimant clicks the tag field    
**Precondition**: Claim Existing/In Creation process  
**Postcondition**:  Tags are visible on display and can be used for filter  
**Basic Flow**:  
1. Claimant clicks the tag field  
1. System shows the list of available tags, so that the user can select one/none/many from that list.  
2. User chooses or doesn't choose Tag(s), then presses done.  
3.System returns to Add Claim page.      

#####[US03.02.01]
**Use Case Name**: Customizing Tags  
**Participating Actors**: Claimant  
**Goal**: Claimant Edit available tags  
**Trigger**: Claimant edits tags  
**Precondition**: Existing claim/ claim creation in progress/ exits at least 1 tag  
**Basic Flow**:  
1. System prompts user with option  
2. User selects option:  
a.	Option = delete:  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;i.	User selects tag  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;ii.	System prompts user confirmation  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;iii.	User confirms  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;iv.	System deletes tag from system  
b.	Option = edit  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;i.	User selects tag  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;ii.	System shows user tag details  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;iii.	User makes changes  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;iv.	System prompts user for confirmation  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;v.	User confirms  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;vi.	System applies changes/updates tag  
c.	Option = add  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;i.	System prompts user with input  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;ii.	User fills in required input  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;iii.	System creates tag  
3.	System refreshes and updates to reflect changes  
**Exceptions**:  
2.c.ii.a)Tag already exists:  
2.c.ii.a.2)Prompt user to change tag name 
2.c.ii.a.3)System returns to 2.c.i  
2.c.ii.b)Tag name too short/long  
2.c.ii.b.2)Prompt user to change tag length  
2.c.ii.b.3)System returns to 2.c.i  

#####[US03.03.01]

public void testDoubleTag(){
		Claim claim = new Claim("hello", null, null, null, null, null);
		// testing for double tags.  does it work. I am assuming my ADD TAG works at this point.//
		int testSize = activity.getTagList(claim).size();
		Tags tag2 = new Tags("tag2","testTag description2");
		Tags tag3 = new Tags("tag3","testTag description3");
		activity.addTag(claim,tag2);
		activity.addTag(claim,tag2);
		Boolean testPresence = activity.checkTag(claim,tag2);
		Boolean testPresence2 = activity.checkTag(claim,tag3);
		assertTrue("Added the tag twice", activity.getTagList(claim).size() == testSize+1);
		assertTrue("Added the tag again", testPresence == true);
		assertTrue("Contains tag 3", testPresence2 == false);
	}
	
	public void testEditTag(){
		Claim claim = new Claim("hello", null, null, null, null, null);
		Tags editTag = activity.getTagList(claim).get(0); 
		//Assume add and present work// now we use them to edit the tags
		activity.removeTag(claim, 0);
		assertTrue("No longer there", activity.checkTag(claim,editTag) == false);
		String old_name = editTag.getName();
		String new_name = "hahaha";
		editTag.setName(new_name);
		assertTrue("name is the same", editTag.getName() != old_name);
		activity.addTagAt(claim,0,editTag);
		assertTrue("is at 0", activity.getTagList(claim).get(0).getName() == new_name);
	}
	
	public void testDeleteTag(){
		//ASSUME ALL ELSE WORKS> this deletes as tag and checks if it is still in the list
		Claim claim = new Claim("hello", null, null, null, null, null);
		int not_there = activity.getTagList(claim).size();
		Tags to_remove = activity.getTagList(claim).get(0);
		activity.removeTag(claim,0);
		assertTrue("stil there", activity.checkTag(claim,to_remove) == false);
		assertTrue("not there any more????", activity.getTagList(claim).size() == not_there-1);
	}
**Use Case name**: Filter claim  

public void testFilterbyTag(){
		Tags tag = new Tags("filter_test","this is a filter test");
		
		for(Claim claim:ClaimList.getClaims()){
			if(claim.isPresent(tag)){
				ClaimList.addFiltered(claim);
			}
		}
         assertTrue("added properly", ClaimList.getFiltered().size()>0);
	}
**Participating Actors**: Claimant    
**Goal**: Filter claims by tag    
**Trigger**: Claimant clicks on the search field  
**Precondition**: Existing claims in view and Claimant has navigated to the Claim List Page    
**Postcondition**: Only matching claims in view  
**Basic flow**:    
1. Claimant clicks on the search field  
2. System displays a list of tags for the User to choose from  
3. User can select one or more tags from the list  
4. System updates view   
5. User selects desired claim  
6. view and input reset to default values:  

###Expense Items / Overall
#####[US04.01.01]
      public void testExpenseItem(){
		Date date = new Date();
		BigDecimal amount = new BigDecimal(45.50);
		ExpenseItem expenseItem = new ExpenseItem("name","air fare","description","USD",amount,date);
		assertNotNull("date not initialized",expenseItem.getDate());
		assertNotNull("category not initialized",expenseItem.getCategory());
		assertNotNull("description not initialized",expenseItem.getDescription());
		assertNotNull("amount not initialized",expenseItem.getAmount());
		assertNotNull("currency not initialized",expenseItem.getCurrency());
		assertNotNull("name not initialized",expenseItem.getName());
	}

**Use Case Name**: NewExpenseItem   
**Participating Actors**: Claimaint   
**Goal**: Claimant creates a new expense item for a claim   
**Trigger**: Claimaint chooses Add Item from the Claim page  
**Precondition**: The claimant has chosen a claim and is on the claim page.   
**Postcondition**:The new expense item is added to the expense items of that particular claim.   
**Basic Flow**:  
1. System displays details of claim  
2. Claimaint selects add item  
3. System opens page with information about the new item to fill in  
4. Claimant fills in all or some of the information requested  
5. Claimant presses done   
6. System adds the item to the claim's expense items and returns to claim info page  

**Exceptions**:   
2.Claim status is submitted or approved and edits are no longer allowed  
2.1 Toast shows up saying "no edits allowed" (stays on claim info page)   

#####[US04.02.01]  
	public void testCategory(){
		Date date = new Date();
		BigDecimal amount = new BigDecimal(45.50);
		ExpenseItem expenseItem = new ExpenseItem("name","air fare","description","USD",amount,date);
		boolean i = false;
		if (expenseItem.getCategory().equals("air fare") || 
				expenseItem.getCategory().equals("round transport") || 
				expenseItem.getCategory().equals("vehicle rental") || 
				expenseItem.getCategory().equals("private automobile") || 
				expenseItem.getCategory().equals("fuel") || 
				expenseItem.getCategory().equals("parking") || 
				expenseItem.getCategory().equals("registration") || 
				expenseItem.getCategory().equals("accomodation") || 
				expenseItem.getCategory().equals("meal") || 
				expenseItem.getCategory().equals("supplies")) { 
			i=true;
		}
		assertTrue("Category is not one of the required categories",i);
	}
**Use Case Name**: ExpenseItemCategorySelection  
**Participating Actors**: Claimant   
**Goal**: Claimaint is able to successfully choose from air fare, ground transport, vehicle rental, private automobile, fuel, parking, registration, accommodation, meal, or supplies as the expense item category when creating/editing an expense item  
**Trigger**: Claimaint selects the category option for an expense item  
**Precondition**:  The claimaint is currently creating/editing a valid expense item on the new expense item/edit expense item page  
**Postcondition**: The category of the expense item is now the category that the claimant selected from the possible choices  
**Basic Flow**:   
1. claimaint selects the category option  
2. system prompts claimant to choose a category from a spinner  
3. claimant selects category  
4. system shows the selected category in the view for category  

**Exceptions**:   
3.claimaint does not choose anything from the spinner  
3.1 system stops showing spinner  
3.2 category view does not change from what it was previously  

#####[US04.03.01] 
	public void testCurrency(){
		Date date = new Date();
		BigDecimal amount = new BigDecimal(45.50);
		ExpenseItem expenseItem = new ExpenseItem("name","air fare","description","USD",amount,date);
		boolean i = false;
		if (expenseItem.getCurrency().equals("CAD") || 
				expenseItem.getCurrency().equals("USD") || 
				expenseItem.getCurrency().equals("EUR") || 
				expenseItem.getCurrency().equals("GBP") || 
				expenseItem.getCurrency().equals("CHF") || 
				expenseItem.getCurrency().equals("JPY") || 
				expenseItem.getCurrency().equals("CNY")) { 
			i=true;
		}
		assertTrue("currency is not one of the required currencies",i);
	}
**Use Case Name**: ExpenseItemCurrencySelection  
**Participating Actors**: Claimant   
**Goal**: Claimaint is able to successfully choose from CAD, USD, EUR, GBP, CHF, JPY, CNY as the expense item currency when creating/editing an expense item  
**Trigger**: Claimaint selects the currency option for an expense item  
**Precondition**:  The claimaint is currently creating/editing a valid expense item on the new expense item/edit expense item page  
**Postcondition**: The currency of the expense item is now the currency that the claimant selected from the possible choices  
**Basic Flow**:   
1. claimaint selects the currency option  
2. system prompts claimant to choose a currency from a spinner  
3. claimant selects currency  
4. system shows the selected currency in the view for currency  

**Exceptions**:   
3.) claimant does not choose anything from the spinner  
3.1) system stops showing spinner  
3.2) currency view does not change from what it was previously  

#####[US04.04.01]
     public void testFlag(){
		Date date = new Date();
		BigDecimal amount = new BigDecimal(45.50);
		ExpenseItem expenseItem = new ExpenseItem("name","air fare","description","USD",amount,date);
		//passes if item has a flag
		assertEquals("Item does have a flag", true, expenseItem.getFlag());
		
		//passes if item does not have a flag
		//assertEquals("Item does not have a flag", false, expenseItem.getFlag());
	}
**Use Case Name**: ExpenseItemFlag  
**Participating Actors**: Claimant   
**Goal**: Claimaint flags an expense item as incomplete  
**Trigger**: Claimaint presses the flag button on the item page  
**Precondition**: Claimaint has selected an expense item from a claim and is viewing the item page  
**Postcondition**: The expense item has a flag  
**Basic Flow**:   
1. Claimaint presses the flag button  
2. System updates flag to pressed position - item is flagged (flag is now red)  

**Exceptions**:   
2) flag is already in pressed position  
2.1) system updates item to unflagged instead of flagged (flag is no longer red)  

#####[US04.05.01] 
	public void testViewItem(){
		ExpenseItemActivity activity = startExpenseItemActivity();
		
		TextView nameView = (TextView) activity.findViewById(R.id.textItemName);
		ViewAsserts.assertOnScreen(activity.getWindow().getDecorView(),nameView);
		TextView categoryView = (TextView) activity.findViewById(R.id.textCategory);
		ViewAsserts.assertOnScreen(activity.getWindow().getDecorView(),categoryView);
		TextView descriptionView = (TextView) activity.findViewById(R.id.textItemDescription);
		ViewAsserts.assertOnScreen(activity.getWindow().getDecorView(),descriptionView);
		TextView currencyView = (TextView) activity.findViewById(R.id.textItemCurrency);
		ViewAsserts.assertOnScreen(activity.getWindow().getDecorView(),currencyView);
		TextView dateView = (TextView) activity.findViewById(R.id.textDate);
		ViewAsserts.assertOnScreen(activity.getWindow().getDecorView(),dateView);
		CheckBox flagView = (CheckBox) activity.findViewById(R.id.checkBox1);
		ViewAsserts.assertOnScreen(activity.getWindow().getDecorView(),flagView);	
	}
**Use Case Name**: ExpenseItemView    
**Participating Actors**: Claimant     
**Goal**: Claimaint can see the details of an expense item  
**Trigger**: Claimaint presses the expense item in the expense items for a claim  
**Precondition**: Claimaint has selected a claim and is viewing the claim page  
**Postcondition**: N/A  
**Basic Flow**:   
1. System goes to item page after trigger   
2. System has the information of an expense item listed on that page  

#####[US04.06.01]     
	public void testEditItem(){
		Date date = new Date();
		BigDecimal amount = new BigDecimal(45.50);
		ExpenseItem expenseItem = new ExpenseItem("name","air fare","description","USD",amount,date);
		Date date2 = new Date();
		BigDecimal amount2 = new BigDecimal(800.23);
		expenseItem.setName("name2");
		expenseItem.setCategory("parking");
		expenseItem.setDescription("description2");
		expenseItem.setCurrency("CAD");
		expenseItem.setAmount(amount2);
		expenseItem.setDate(date2);
		expenseItem.setFlag(true);
		
		assertEquals("date not initialized",date2,expenseItem.getDate());
		assertEquals("category not initialized","parking",expenseItem.getCategory());
		assertEquals("description not initialized","description2",expenseItem.getDescription());
		assertEquals("amount not initialized",amount2,expenseItem.getAmount());
		assertEquals("currency not initialized","CAD",expenseItem.getCurrency());
		assertEquals("name not initialized","name2",expenseItem.getName());
	}
**Use Case Name**: EditExpenseItem  
**Participating Actors**: Claimaint   
**Goal**: Claimant updates any fields associated with an item of a claim.   
**Trigger**:Claimant chooses the edit option from the item page.  
**Precondition**: Claimant has chosen a claim and an item in that claim and is on the item page   
**Postcondition**: The expense item's attributes have been updated to match the claimaints changes.   
**Basic Flow**:  
1. System displays details of expense item   
2. Claimaint selects "edit"   
3. System opens edit page with the current information about the item   
4. Claimant changes all or some of the item attributes   
5. Claimant presses done   
6. System updates the item and returns to the item page   

**Exceptions**:  
2)Claim status is submitted or approved and edits are no longer allowed  
2.1)Toast shows up saying "no edits allowed" (stays on item info page)  

#####[US04.07.01]  
	public void testdeleteExpense() throws AlreadyExistsException {
		Date date = new Date();
		BigDecimal amount = new BigDecimal(45.50);
		Date date1 = new Date();
		Date date2 = new Date();
		User user = new User("name");
		ExpenseItem expense = new ExpenseItem("name","air fare","description","USD",amount,date);
		Claim claim = new Claim("Claim",date1,date2,"description", user,2);
		
		claim.addItem(expense);
		assertTrue("Expense was not added to expense list", 
				claim.getExpenseItems().size() > 0 && claim.getExpenseItems().contains(expense));
		
		claim.removeItem(0);
		assertTrue("Expense was not removed from expense list", 
				claim.getExpenseItems().size() == 0 && !claim.getExpenseItems().contains(expense));
	}
**Use Case Name**: DeleteExpenseItem  
**Participating Actors**: Claimant  
**Goal**: Claimant removes an expense item from a claim  
**Trigger**: Claimant chooses the delete expense item option  
**Precondition**: Claimant selected an expense item and changes are allowed to the claim it belongs to  
**Postcondition**: Expense item gets removed from the list of expense items of the claim it belongs to  
**Basic Flow**:  
1.	System displays details of the expense item  
2.	Claimant selects delete expense item option  
3.	System prompts user if they want to delete the expense item  
4.	Claimant confirms deletion  
5.	System removes the expense item from the list of expense items of the claim it belongs to and returns back to display of claim details  

**Exceptions**:   
4.Claimant cancels deletion  
4.1.	Return to step 1  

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

###Expense Items / Listing  
#####[US05.01.01]  
	public void testExpenseOrder() throws AlreadyExistsException{
		Date date5 = new Date();
		Date date4 = new Date();
		User user = new User("name");
		Claim claim = new Claim("Claim",date5,date4,"description", user,2);;
		Date date1 = new Date();
		BigDecimal amount1 = new BigDecimal(45.50);
		Date date2 = new Date();
		BigDecimal amount2 = new BigDecimal(600.34);
		Date date3 = new Date();
		BigDecimal amount3 = new BigDecimal(12.45);
		ExpenseItem expenseItem1 = new ExpenseItem("name1","air fare","description1","USD",amount1,date1);
		ExpenseItem expenseItem2 = new ExpenseItem("name2","ground transport","description2","USD",amount2,date2);
		ExpenseItem expenseItem3 = new ExpenseItem("name3","accomodation","description3","USD",amount3,date3);
		claim.addItem(expenseItem1);
		claim.addItem(expenseItem2);
		claim.addItem(expenseItem3);
		
		
		assertEquals("not in order of entry",expenseItem1,claim.getExpenseItems().get(0));
		assertEquals("not in order of entry",expenseItem2,claim.getExpenseItems().get(1));
		assertEquals("not in order of entry",expenseItem3,claim.getExpenseItems().get(2));
	}

**Use Case Name**: ViewExpenseItems   
**Participating Actors**: Claimant   
**Goal**: Claimant can see the list of expense items associated with a claim  
**Trigger**: Claimant presses a claim in the list of claims  
**Precondition**: At least one claim must exist.  
**Postcondition**: Claimant can see the expense items on the claim info page.  
**Basic Flow**:    
1. Claimant selects a claim from their list of claims  
2. System displays the claim info page, including the list of all items associated to that claim.  

**Exceptions**:  
2. There are no items in the selected claim  
2.1. The claim info page shows an empty list  

###Expense Items / Receipts
#####[US06.01.01]
    public void testImageButton(){
		ExpenseItemActivity activity = startExpenseItemActivity();
		View buttonImage=activity.findViewById(R.id.buttonImage);
		assertTrue("receiptImageView should be an instanceof ImageButton",buttonImage.getClass() == ImageButton.class);
	}
**Use Case Name**: Taking photograph of a receipt  
**Participating Actors**: Claimant  
**Goal**: Being able to save the photo of the receipt for every expense item  
**Trigger**: Claimaint presses an empty imageButton inside expense item page   
**Precondition**: Claimaint has selected a expense item and is currently viewing (or creating) the expense item   
**Postcondition**: A photo of the receipt is taken, and shown inside the expense item page  
**Basic Flow**:  
1. User click on an empty ImageButton.  
2. User is asked to select a camera app  
3. User takes a photo using the selected camera app  
4. User click accept, and the photo shows up on the expnese item page   

**Exceptions**:  
4.No image is returned from the camera app  
4.1 System returns to 2  

#####[US06.02.01] 
    public void testImageView(){
		ViewPhotoActivity activity = startViewPhotoActivity();
		View receiptImageView = (ImageView)activity.findViewById(R.id.receiptImageView);
		assertNotNull("Fail to allocate image view",receiptImageView);
		assertTrue("receiptImageView should be an instanceof ImageView",receiptImageView.getClass() == ImageView.class);
	}
**Use Case Name**: Viewing photograph of a receipt  
**Participating Actors**: Claimant  
**Goal**: Being able to view the photo of the receipt for every expense item  
**Trigger**: Claimaint presses a imageButton "loaded" with a receipt photo inside expense item page  
**Precondition**: Claimaint is viewing an expnese item, and there is already a photo added under the current expnese item  
**Postcondition**: A maximized receipt photo is shown on the screen   
**Basic Flow**:
1. User click on an ImageButton loaded with an exisiting receipt photo  
2. User is sent to another activity, and a maximized receipt photo is shown on the screen   

#####[US06.03.01]
    public void testDeleteImage(){
		ExpenseItemActivity activity = startExpenseItemActivity();
		activity.deleteReceiptPhoto();
		assertTrue("After deleting the receiptphoto, getReceiptPhoto() should return null",activity.getReceiptPhoto()==null);
	}
**Use Case Name**: Retaking photograph of a receipt  
**Participating Actors**: Claimant  
**Goal**: be able to retake the photo of the receipt   
**Trigger**: Claimaint presses the retake photo button  
**Precondition**: Claimaint is viewing an expnese item, and there is already a photo added under the current expnese item  
**Postcondition**: The exisiting photo is removed. Re-assign the ImageButton's onclick listener from viewing photo to taking photo  
**Basic Flow**:
1. User click on the re-take photo button  
2. The exisiting photo is deleted  
3. User click on the ImageButton to start the camera  

#####[US06.04.01]
    public void testImageSize(){
		ViewPhotoActivity activity = startViewPhotoActivity();
		ImageView receiptImageView = (ImageView)activity.findViewById(R.id.receiptImageView);
		if((BitmapDrawable)receiptImageView.getDrawable()==null){
			fail("Receipt photo is not loaded inside the image view");
			return;
		}
		Bitmap imageBitMap = ((BitmapDrawable)receiptImageView.getDrawable()).getBitmap();
		assertTrue("photo should be smaller then 65536 bytes",imageBitMap.getByteCount()<65536);
	}
**Use Case Name**: Limiting image file size  
**Participating Actors**: None   
**Goal**: Ensure the size of the receipt photo is controlled under an reasonable size     
**Trigger**: When a photo is returned from the camera     
**Precondition**: A photo is taken with the camera    
**Postcondition**: Accept the photo if it's size is under 65536 bytes otherwise reject the photo and promot an error message  
**Basic Flow**:  
1. User clicks accept photo inside camera app  
2. Check photo size  
3. Delete the photo and show error message if the photo's size is over 65536 bytes  

**Exceptions**:  
1.No image is returned from the camera app (a null point) 

###Expense Claims / Statuses
#####[US07.01.01]
	// US07.01.01 - Submission of claim, allowing no edits thereafter
	public void testSubmitStatus() throws AlreadyExistsException {
		// Make new claim and add to claims list
		ClaimList claimList = new ClaimList();
		Date date1 = new Date();
		Date date2 = new Date();
		Claim claim = new Claim("name1", date1, date2, "description1", "Approved", "Megan");
		claimList.addClaim(claim);
		// Note: setStatus automatically handles valid changes to status
		// If a call is not valid, nothing happens, and the status remains the same
		// Set status to submitted
		claim.setStatus("Submitted");
		assertTrue("Status was not changed to submitted", claim.getStatus() == "Submitted");
		// Select the claim via controller
		claimList.setSelected(claim);
		// Start ClaimActivity and make it output data from claim
		ClaimActivity activity = getActivity();
		activity.showSelectedClaim();
		// Make sure status was changed to submitted
		String claimStatus = activity.getFormFragment().getStatus();
		assertEquals("Claim doesn't show as submitted, even though it is", "Submitted", claimStatus);
		// Try editing the claim, should fail since claim is in submitted status
		try {
			claim.setDescription("Hello world!");
			assertTrue("Not supposed to be able to edit submitted status", false);
		} catch (Exception e) {
			e.printStackTrace();
		}
	}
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
	//US07.02.01 - Visual warning of missing values
	public void testIncompleteClaimPrompt() {
		// Start ClaimActivity, should be blank since its a new claim
		ClaimActivity activity = getActivity();
		// May not end up being a button, but click the submit button
		Button submitButton = (Button) activity.getSubmitButton();
		submitButton.performClick();
		FormFragment formFragment = activity.getFormFragment();
		EditText description = (EditText) formFragment.editDescription();
		assertTrue("Missing value prompt was not initiated", description.getHintTextColors() == formFragment.colorStateList);
	}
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
	// US07.03.01 - Returning a claim, allowing edits thereafter
	public void testReturnedStatus() throws AlreadyExistsException {
		// Make new claim and add to claims list
		Date date1 = new Date();
		Date date2 = new Date();
		ClaimList claimList = new ClaimList();
		Claim claim = new Claim("name1", date1, date2, "description1", "Approved", "Megan");
		claimList.addClaim(claim);
		// Make sure claim is in submitted status
		claim.setStatus("Submitted");
		assertTrue("Status was not changed to submitted", claim.getStatus() == "Submitted");
		// Set status to returned
		claim.setStatus("Returned");
		assertTrue("Status was not changed to returned", claim.getStatus() == "Returned");
		// Select the claim via controller
		claimList.setSelected(claim);
		// Start ClaimActivity and make it output data from claim
		ClaimActivity activity = getActivity();
		activity.showSelectedClaim();
		// Make sure status was changed to returned
		String claimStatus = activity.getFormFragment().getStatus();
		assertEquals("Claim doesn't show as submitted, even though it is", "Returned", claimStatus);
		// Try editing the claim, should work since claim is in returned status
		try {
			claim.setDescription("Hello world!");
		} catch (Exception e) {
			e.printStackTrace();
			assertTrue("Supposed to be able to edit returned status", false);
		}
	}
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
	public void testApprovedStatus() throws AlreadyExistsException {
		// Make new claim and add to claims list
		Date date1 = new Date();
		Date date2 = new Date();
		ClaimList claimList = new ClaimList();
		Claim claim = new Claim("name1", date1, date2, "description1", "Approved", "Megan");
		claimList.addClaim(claim);
		// Make sure claim is in submitted status
		claim.setStatus("Submitted");
		assertTrue("Status was not changed to submitted", claim.getStatus() == "Submitted");
		// Set status to approved
		claim.setStatus("Approved");
		assertTrue("Status was not changed to approved", claim.getStatus() == "Approved");
		// Start ClaimActivity and make it output data from claim
		ClaimActivity activity = getActivity();
		activity.showSelectedClaim();
		// Make sure status was changed to approved
		String claimStatus = activity.getFormFragment().getStatus();
		assertEquals("Claim doesn't show as submitted, even though it is", "Approved", claimStatus);
		// Try editing the claim, should fail since claim is in approved status
		try {
			claim.setDescription("Hello world!");
			assertTrue("Not supposed to be able to edit approved status", false);
		} catch (Exception e) {
			e.printStackTrace();
		}
	}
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
	public void testApproverComments() {
		// Make new claim
		Date date1 = new Date();
		Date date2 = new Date();
		Claim claim = new Claim("name1", date1, date2, "description1", "Approved", "Megan");
		// Make new user who will act as approver, and his comments
		User approver = new User("Megan");
		String comment = "";
		// Make sure claim is in submitted status
		claim.setStatus("Submitted");
		assertTrue("Status was not changed to submitted", claim.getStatus() == "Submitted");
		// Claimant approves the claim
		// Set status to approved
		claim.setStatus("Approved");
		assertTrue("Status was not changed to approved", claim.getStatus() == "Approved");
		claim.setApprover(approver);
		comment = "Looking good!";
		claim.setComment(comment);
		// Make sure approver and his comments are correct
		assertTrue("Not the right approver", claim.getApprovers().equals(approver));
		assertTrue("Comment is not correct", claim.getComment().matches(comment));
		claim = new Claim("name1", date1, date2, "description1", "Approved", "Megan");
		// Make sure claim is in submitted status
		claim.setStatus("Submitted");
		assertTrue("Status was not changed to submitted", claim.getStatus() == "Submitted");
		// Claimant returns the claim
		// Set status to returned
		claim.setStatus("Returned");
		assertTrue("Status was not changed to returned", claim.getStatus() == "Returned");
		claim.setApprover(approver);
		comment = "Needs some fixing...";
		claim.setComment(comment);
		// Make sure approver and his comments are correct
		assertTrue("Not the right approver", claim.getApprovers().equals(approver));
		assertTrue("Comment is not correct", claim.getComment().matches(comment));
	}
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
    //US08.01.01
    public void testclaimUI() {
        ApproverActivity activity = startApproverActivity();
        TextView nameView = (TextView) activity.findViewById(R.id.textApproverClaimName);
        ViewAsserts.assertOnScreen(activity.getWindow().getDecorView(),nameView);
        TextView dateView = (TextView) activity.findViewById(R.id.textApproverStarttoEndDate);
        ViewAsserts.assertOnScreen(activity.getWindow().getDecorView(),dateView);
        TextView descriptionView = (TextView) activity.findViewById(R.id.textApproverClaimDescription);
        ViewAsserts.assertOnScreen(activity.getWindow().getDecorView(),descriptionView);
        ListView totalSumView = (ListView) activity.findViewById(R.id.ApproverlistTotalSum);
        ViewAsserts.assertOnScreen(activity.getWindow().getDecorView(),totalSumView);
        ListView expenseView = (ListView) activity.findViewById(R.id.ApproverlistExpenseItems);
        ViewAsserts.assertOnScreen(activity.getWindow().getDecorView(),expenseView);}
    private ApproverActivity startApproverActivity(){
        Intent intent = new Intent();
        setActivityIntent(intent);
        return (ApproverActivity) getActivity();}

    //US08.02.01
    public void testsortItem() throws ParseException {
        String approver = "Sarah";
        User user = new User(approver);
        Date d1 = format.parse("01-02-1232");
        Date d2 = format.parse("01-02-2134");
        Claim claim1 = new Claim("c1", d1, d2, "Blah", user);
        Date d3 = format.parse("01-02-1233");
        Date d4 = format.parse("01-02-2134");
        Claim claim2 = new Claim("c1", d3, d4, "Blah", user);
        Date d5 = format.parse("01-02-1234");
        Date d6 = format.parse("01-02-2134");
        Claim claim3 = new Claim("c1", d5, d6, "Blah", user);
        claim1.setStatus("Submitted");
	claim3.setStatus("Submitted");
	claim2.setStatus("Submitted");
	ClaimListController.addClaim(claim3);
	ClaimListController.addClaim(claim2);
	ClaimListController.addClaim(claim1);
	ClaimListController.getClaimList().sort();
        ArrayList<Claim> submittedClaims = ClaimListController.getClaimList().getSubmittedclaims();
        assertTrue("first item is claim 1",user.getToApprove().getClaims().get(0).equals(claim1));
        assertTrue("first item is claim 2",user.getToApprove().getClaims().get(1).equals(claim2));
        assertTrue("first item is claim 3",user.getToApprove().getClaims().get(2).equals(claim3));
        }
    //US08.04.01 test case - see US05.01.01 test case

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
    public void testitemUI() {
        ApproverItemActivity activity = startApproverItemActivity();
        TextView nameView = (TextView) activity.findViewById(R.id.textApproverItemName);
        ViewAsserts.assertOnScreen(activity.getWindow().getDecorView(),nameView);
        TextView categoryView = (TextView) activity.findViewById(R.id.textApproverCategory);
        ViewAsserts.assertOnScreen(activity.getWindow().getDecorView(),categoryView);
        TextView descriptionView = (TextView) activity.findViewById(R.id.textApproverItemDescription);
        ViewAsserts.assertOnScreen(activity.getWindow().getDecorView(),descriptionView);
        TextView currencyView = (TextView) activity.findViewById(R.id.textApproverItemCurrency);
        ViewAsserts.assertOnScreen(activity.getWindow().getDecorView(),currencyView);
        TextView dateView = (TextView) activity.findViewById(R.id.textApproverDate);
        ViewAsserts.assertOnScreen(activity.getWindow().getDecorView(),dateView);}
    private ApproverItemActivity startApproverItemActivity(){
        Intent intent = new Intent();
        setActivityIntent(intent);
        return (ApproverItemActivity) getActivity();}
        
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
    public void testaddComment() throws ParseException {
        String name = "Sarah";    
        User user = new User(name);
        Date d1 = format.parse("01-02-1233");
        Date d2 = format.parse("01-02-2134");
        Claim claim = new Claim("c1", d1, d2, "Blah", user);
	claim.setStatus("Submitted");
	ClaimListController.addClaim(claim);
	ClaimListController.getClaimList().getClaim(0).setComment("Great");
	assertEquals("comment got set", ClaimListController.getClaimList().getClaim(0).getComment(), "Great");	
        }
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
    public void testapproveClaim() throws ParseException, CantApproveOwnClaimException {
        String n = "leah";
        String name = "Sarah";
        User user = new User(name);
        Date d1 = format.parse("01-02-1233");
        Date d2 = format.parse("01-02-2134");
        Claim claim = new Claim("c1", d1, d2, "Blah", user);
	claim.setStatus("Submitted");
	ClaimListController.addClaim(claim);
	ClaimListController.getClaimList().getClaim(0).approveClaim(n);
	assertTrue("Status = Approved?" , ClaimListController.getClaimList().getClaim(0).getStatus().equals("Approved"));
	assertTrue("Name is set?", ClaimListController.getClaimList().getClaim(0).getApprovers().contains(name));
    }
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
    // US08.08.01
    public void testreturnClaim() throws ParseException, CantApproveOwnClaimException {
        String n = "leah";
        String name = "Sarah";
        User user = new User(name);
        Date d1 = format.parse("01-02-1233");
        Date d2 = format.parse("01-02-2134");
        Claim claim = new Claim("c1", d1, d2, "Blah", user);
        claim.setStatus("Submitted");
	ClaimListController.addClaim(claim);
	ClaimListController.getClaimList().getClaim(0).returnClaim(n);
	assertTrue("Status = returned?", ClaimListController.getClaimList().getClaim(0).getStatus().equals("Returned"));
	assertTrue("Name is set?", ClaimListController.getClaimList().getClaim(0).getApprovers().contains(name));
    }
    // US08.09.01
    public void testrestrictions() throws ParseException, CantApproveOwnClaimException{
        boolean thrown1 = false;
        boolean thrown2 = false;
        String approver = "Sarah";
        User user = new User(approver);
        Date d1 = format.parse("01-02-1233");
        Date d2 = format.parse("01-02-2134");
        Claim claim = new Claim("c1", d1, d2, "Blah", user);
	claim.setStatus("Submitted");
	ClaimListController.addClaim(claim);
	try {
		ClaimListController.getClaimList().getClaim(0).returnClaim(approver);
	} catch (CantApproveOwnClaimException e) {
		thrown1 = true;
	}
	try {
		ClaimListController.getClaimList().getClaim(0).approveClaim(approver);;
	} catch (CantApproveOwnClaimException e) {
		thrown2 = true;
	}
        assertTrue("exception thrown", thrown1);
        assertTrue("exception thrown", thrown2);
    }  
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
    public void testlogin() throws AlreadyExistsException {
        User user = new User("Sarah");
	assertTrue("Can retrieve accounts", UserListController.getUserList().contains(user));
    }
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
    public void testaddAccount() throws AlreadyExistsException{
        boolean thrown = false;
        User user = new User("Sarah");
	UserListController.getUserList().addUser(user);
        assertTrue("User Added", UserListController.getUserList().get(0).getUserName().equals(user));
        try {
            UserListController.getUserList().addUser(user);
        } catch (AlreadyExistsException e){
            thrown = true;
        }
        assertTrue("Cannot create two accounts with the same email", thrown);}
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
