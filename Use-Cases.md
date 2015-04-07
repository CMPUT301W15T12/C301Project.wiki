#Use Case List  
 [Expense Claims / Overall](#expense-claims--overall) | [Expense Claims / Listings](#expense-claims---listings)   
 [Expense Claims / Tags](#expense-claims--tags) | [Expense Items / Overall](#expense-items--overall)   
 [Expense Items / Listing](#expense-items--listing) | [Expense Items / Receipts](#expense-items--receipts)   
 [Expense Claims / Statuses](#expense-claims--statuses) | [Expense Claims / Approval](#expense-claims--approval)   
 [Expense Claims / Offline](#expense-claims--offline) | [Geolocation](#geolocation) | [Other](#other)     
###Expense Claims / Overall  
#####[US01.01.01,US01.02.01]  
```java
//US.01.01.01
public void testCreatingClaim(){
	String name = "travel to Toronto";
	Date startDate = new GregorianCalendar().getTime(); //Default to now when no input is supplied
	Date endDate = new GregorianCalendar(2015,GregorianCalendar.MARCH,21).getTime();
	String description = "This is a fake claim";
	User user = new User("Jim", "123");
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

//US01.02.01
public void testDestination() throws AlreadyExistsException{
	Location loc = new Location("dummyprovider");
	loc.setLatitude(20.3);
	loc.setLongitude(52.6);
		
	Date startDate = new GregorianCalendar().getTime(); //Default to now when no input is supplied
	Date endDate = new GregorianCalendar(2015,GregorianCalendar.MARCH,21).getTime();
		
	Claim claim = new Claim("name",  startDate, endDate, "description",new User("Sarah", "123"), 0);
	claim.addDestination(new Destination("name", "desc", loc));
		
	assertEquals(claim.getDestination().get(0).getDestination(), "name");
	assertEquals(claim.getDestination().get(0).getDescription(), "desc");
}
```   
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
```java
public void testViewItem() throws ParseException, AlreadyExistsException{
	ClaimActivity activity = getExpenseItemActivity();
		
	TextView nameView = (TextView) activity.findViewById(R.id.textClaimName);
	ViewAsserts.assertOnScreen(activity.getWindow().getDecorView(),nameView);
	assertEquals(nameView.getText().toString(),"name - In Progress");
		
	TextView dateView = (TextView) activity.findViewById(R.id.textStarttoEndDate);
	ViewAsserts.assertOnScreen(activity.getWindow().getDecorView(),dateView);
	assertEquals(dateView.getText().toString(),"01/01/1232 - 01/01/2134");
		
	TextView descriptionView = (TextView) activity.findViewById(R.id.textClaimDescription);
	ViewAsserts.assertOnScreen(activity.getWindow().getDecorView(),descriptionView);
	assertEquals(descriptionView.getText().toString(),"desc");
		
	TextView descView = (TextView) activity.findViewById(R.id.textClaimDestinations);
	ViewAsserts.assertOnScreen(activity.getWindow().getDecorView(),descView);
	assertEquals(descView.getText().toString(),"");
		
	TextView currencyView = (TextView) activity.findViewById(R.id.listTotalSum);
	ViewAsserts.assertOnScreen(activity.getWindow().getDecorView(),currencyView);
	assertEquals(currencyView.getText().toString(),"12 USD");
}
```  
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
```java
public void testEditClaim(){
	String oldName = "travel to Toronto";
	String newName = "travel to Calgary";
	Date startDate = new GregorianCalendar().getTime(); //Default to now when no input is supplied
	Date endDate = new GregorianCalendar(2015,GregorianCalendar.MARCH,21).getTime();
	String description = "This is a fake claim";
	User user = new User("Jim", "123");
	int id = 0;

	Claim claim = new Claim(oldName,  startDate, endDate, description,user,id);
	claim.setName(newName);
	assertEquals("Name is not updated", newName, claim.getName());
		
	claim.setStatus("Submitted");
	assertFalse(claim.editable());
}
```   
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
```java
public void testdeleteClaim(){
	ClaimListController clc  = new ClaimListController();
	clc.clear();
	User user = new User("Jim", "123");
	int id = clc.addClaim("my claim",  new GregorianCalendar().getTime(), new GregorianCalendar().getTime(), "decription",user);
	assertEquals(clc.getClaim(id).getName(), "my claim");
	clc.removeClaim(id);
	assertTrue(clc.size() == 0);
}
```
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
```java
public void testSave(){
	ClaimListController claimListController = new ClaimListController();		
	User claimantA =  new User("Jim", "123");
	int id = claimListController.addClaim(	"Claim 1", 
						new GregorianCalendar().getTime(),
						new GregorianCalendar().getTime(),
						"description",
						claimantA);	
	Claim claim = claimListController.getClaim(id);
	ESClient esClient = new ESClient();
	esClient.saveRecordToServer();
	//delete created record, so other tests can start with a fresh claimlist
	claimListController.removeClaim(id);
}
```   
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
```java
public void testaddDestinationLocation(){
	//get a fake location to add (earlier tests are testing the ability to get the test properly
	Location loc = new Location("dummyprovider");
	loc.setLatitude(20.3);
	loc.setLongitude(52.6);
		
	//mandatory
	Destination destination = new Destination("destination", "desc", loc);
	assertTrue(destination.getLocation().equals(loc));
}
```   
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
```java
public void testColorAndText() throws ParseException, AlreadyExistsException{
	ClaimListActivity activity = startApproverItemActivity();	

	ListView claimView = (ListView) activity.findViewById(R.id.listViewClaims);
	ViewAsserts.assertOnScreen(activity.getWindow().getDecorView(),claimView);
		
	//check that the furthest claim is red and that the newest claim is first
	View view1 = claimView.getAdapter().getView(0, null, null);
	TextView tv1 = (TextView) view1.findViewById(R.id.txt);	
	assertEquals(tv1.getCurrentTextColor(), Color.RED);
	assertEquals(tv1.getText().toString(), "[01/01/1300] name3 - In Progress\n12 USD\nname\ntag1");
		
	//check that the medium claim is blue
	View view2 = claimView.getAdapter().getView(1, null, null);
	TextView tv2 = (TextView) view2.findViewById(R.id.txt);	
	assertEquals(tv2.getCurrentTextColor(), Color.BLUE);
	assertEquals(tv2.getText().toString(), "[01/02/1250] name2 - In Progress\nname");
		
	//check that the closest claim is green and that the oldest claim is last
	View view3 = claimView.getAdapter().getView(2, null, null);
	TextView tv3 = (TextView) view3.findViewById(R.id.txt);	
	assertEquals(tv3.getCurrentTextColor(), Color.GREEN);
	assertEquals(tv3.getText().toString(), "[01/01/1200] name1 - In Progress\nname");
}
```   
**Use Case Name**: ListClaim  
**Participating Actors**: Claimant  
**Goal**: Claimant can view list of all claims  
**Trigger**: Claimant is on claim list page  
**Precondition**: Claims must exist  
**Postcondition**:  Claims are viewable  
**Basic Flow**:  
1. System display shows the list of claims, along with their attributes 

#####[US02.02.01] 
`see test case for US02.01.01`   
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
2.1. The order of these claims are sorted from most recently made to least recently made    

#####[US02.03.01]  
`see test case for US02.01.01`   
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
```java
public void testAddTag() {
	// Create new claim and obtain tags list
	Claim claim = new Claim("name", new Date(), new Date(), "description", new User("Test", "User"), 0); 
		
	// New claim should have no tags
	assertEquals("New claim has tags", 0, claim.getTagList().size());
		
	// Test populating tags list
	for (int i = 1; i <= 10; i++) {
		try {
			String s = String.valueOf(i);
			
			// Add new tag
			claim.addTag(s);
				
			// Make sure tag was properly added
			assertTrue("Tag was not added", claim.getTagList().contains(s));
				
			// Test adding duplicate tag
			try {
				// Read same tag
				claim.addTag(s);
				fail("Should have thrown an exception when adding duplicate tags");
			} catch (Exception e) {
				// Already exists exception thrown when adding duplicate tag
			}
			
			// Check size of tags list
			assertEquals("Tags list was incorrectly populated", i, claim.getTagList().size());
		} catch (Exception e){
			// Already exists exception thrown when adding new tag
			fail("Shouldn't have thrown an exception adding new tags");
		}
	}
}
```   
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
```java
public void testPersonalTags () {
	// Create new User
	User u = new User("test", "account");
	UserListController ul = new UserListController();

	// Add tags to u
	for (int i = 1; i <= 10; i++) {
		u.addTag(String.valueOf(i));
			
		// Make sure the personal tag was added correctly 
		assertTrue("Tag was not properly added to user", u.getTagList().contains(String.valueOf(i)));
			
		// Edit tag (by first removing old tag and adding new
		try {
			u.removeTag(String.valueOf(i));
				
			// Make sure tag was removed
			assertFalse("Tag was not properly removed from user", u.getTagList().contains(String.valueOf(i)));
		} catch (Exception e) {
			// Exception thrown when removing an existing tag
			fail("Shouldn't have failed removing an existing tag");
		}
		
		// Add edited tag
		u.addTag(String.valueOf(i+10));
			
		// Make sure edited personal tag was added correctly 
		assertTrue("Tag was not properly edited", u.getTagList().contains(String.valueOf(i+10)));
	}
	
	// Remove all personal tags 
	while (u.getTagList().size() > 0) {
		u.removeTag(u.getTagList().get(0));
	}
	
	// Make sure tag is empty
	assertEquals("Tags list was not properly emptied", 0, u.getTagList().size());
	
	// Test removing non-existent tag
	try {
		u.removeTag("test");
		
		// Exception not thrown when removing non-existent tag
		fail("Should have thrown exception removing non-existent tag");
	} catch (Exception e) {
		// Exception thrown when removing non-existent tag
	}
}
```   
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
2c.ii. Tag already exists:  
2c.ii.a.1. Does not let user create the tag 
2c.ii.a.2. System stays on manage tags page  
 

#####[US03.03.01]  
```java
public void testFilterByTags () throws AlreadyExistsException {
	String username = "Username";
	int max = 10;
		
	// Create user and claim list controller
	User u = new User(username, "Password");
	ClaimListController clt = new ClaimListController();
		
	// Populate claims list
	for (int i = 1; i <= max; i++) {
		// Add new claim to claims list
		int claimID = clt.addClaim(String.valueOf(i), new Date(), new Date(), "description", u);
			
		// Add tags to claim ({1, ..., i})
		for (int j = 1; j <= i; j++) {
			clt.addTagToClaim(claimID, String.valueOf(j));
		}
	}
		
	// Test filtering by tags
	for (int i = 1; i <= max; i++ ) {
		ArrayList<String> tags = new ArrayList<String>();
			
		for (int j = i; j <= max; j++) {
			// Add tag to filter tags list
			tags.add(String.valueOf(j));

			// Filtered list
			ArrayList<Claim> fcl = clt.filterByTag(username, tags);
				
			// Make sure the filtered tags list is correct
			assertEquals("Filtered by tags list has the wrong number of claims", max - (i-1), fcl.size());
			for (Claim claim : fcl) {
				// Check every claim of filtered list
				boolean bool = false;
					
				for (String tag : claim.getTagList()) {
					// Compare claim's tag list with filter tag list
					if (tags.contains(tag)) bool = true;
				}
				
				// Make sure there was a common tag
				assertTrue("Claim has no common tags", bool);
			}
		}
	}
}
```  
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
```java
public void testExpenseItem(){
	// Make new expense item
	ExpenseItem expenseItem = new ExpenseItem("name","Air Fare","description","USD", new BigDecimal(66.69), new Date(), false);

	// Make sure everything is initialized properly
	assertNotNull("date not initialized", expenseItem.getDate());
	assertNotNull("category not initialized", expenseItem.getCategory());
	assertNotNull("description not initialized", expenseItem.getDescription());
	assertNotNull("amount not initialized", expenseItem.getAmount());
	assertNotNull("currency not initialized", expenseItem.getCurrency());
	assertNotNull("name not initialized", expenseItem.getName());
}
```  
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
```java
public void testCategory(){
	// Make new expense item
	ExpenseItem expenseItem = new ExpenseItem("name","Air Fare","description","USD", new BigDecimal(66.69), new Date(), false);

	try {
		// Try setting no category (should still be valid)
		expenseItem.setCategory(null);
		expenseItem.setCategory("");
	} catch (Exception e) {
		// Exception thrown when setting no category
		fail("Shouldn't have thrown an exception with no category");
	}

	try {
		// Try setting all valid categories 
		for (String category : getInstrumentation().getTargetContext().getResources().getStringArray(R.array.category)) {
			expenseItem.setCategory(category);
		}
	} catch (Exception e){
		// Exception thrown when setting valid category
		fail("Shouldn't have thrown an exception with valid categories");
	}

	try {
		// Try setting invalid category
		expenseItem.setCategory("Invalid");

		// Exception not thrown when setting invalid category
		fail("Should have thrown an exception with an invalid category");
	} catch (Exception e) {
		// Exception thrown when setting invalid category
	}
}
```  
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
```java
public void testCurrency(){
	// Make new expense item
	ExpenseItem expenseItem = new ExpenseItem("name","Air Fare","description","USD", new BigDecimal(66.69), new Date(), false);

	try {
		// Try setting no currency (should still be valid)
		expenseItem.setCurrency(null);
		expenseItem.setCurrency("");
	} catch (Exception e) {
		// Exception thrown when setting no currency
		fail("Shouldn't have thrown an exception with no currency");
	}

	try {
		// Try setting all valid currencies
		for (String currency : getInstrumentation().getTargetContext().getResources().getStringArray(R.array.currency)) {
			expenseItem.setCurrency(currency);
		}
	} catch (Exception e){
		// Exception thrown when setting valid currency
		fail("Shouldn't have thrown an exception with valid currencies");
	}

	try {
		// Try an invalid currency
		expenseItem.setCurrency("Invalid");

		// Exception not thrown when setting invalid currency
		fail("Should have thrown an exception with an invalid currency");
	} catch (Exception e) {
		// Exception thrown when setting invalid category
	}
}
```  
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
```java
public void testFlag(){
	// Make new expense item
	ExpenseItem expenseItem = new ExpenseItem("name","Air Fare","description","USD", new BigDecimal(66.69), new Date(), false);

	// Toggle flag
	expenseItem.setFlag(true);
	assertTrue("Item does not have a flag when it should", expenseItem.getFlag());
	expenseItem.setFlag(false);
	assertFalse("Item does have a flag when it shouldn't", expenseItem.getFlag());
}
```  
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
```java
public void testViewItem() throws ParseException, AlreadyExistsException{
	ExpenseItemActivity activity = getExpenseItemActivity();
	
	TextView nameView = (TextView) activity.findViewById(R.id.textItemName);
	ViewAsserts.assertOnScreen(activity.getWindow().getDecorView(),nameView);
	assertTrue(nameView.getText().toString().equals("name"));
		
	TextView dateView = (TextView) activity.findViewById(R.id.textDate);
	ViewAsserts.assertOnScreen(activity.getWindow().getDecorView(),dateView);
	assertEquals(dateView.getText().toString(),"01/01/1232");
		
	TextView descriptionView = (TextView) activity.findViewById(R.id.textCategory);
	ViewAsserts.assertOnScreen(activity.getWindow().getDecorView(),descriptionView);
	assertEquals(descriptionView.getText().toString(),"");
		
	TextView descView = (TextView) activity.findViewById(R.id.textItemDescription);
	ViewAsserts.assertOnScreen(activity.getWindow().getDecorView(),descView);
	assertEquals(descView.getText().toString(),"description");
		
	TextView currencyView = (TextView) activity.findViewById(R.id.textItemCurrency);
	ViewAsserts.assertOnScreen(activity.getWindow().getDecorView(),currencyView);
	assertEquals(currencyView.getText().toString(),"12 USD");
		
	CheckBox boxView = (CheckBox) activity.findViewById(R.id.checkBoxToFlag);
	ViewAsserts.assertOnScreen(activity.getWindow().getDecorView(),boxView);
	assertEquals(boxView.isChecked(),true);
}
```   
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
```java
public void testEditItem() throws AlreadyExistsException{
	// Make new expense item
	Date date = new Date();
	Date date2 = new Date();
	BigDecimal amount = new BigDecimal(66.69);
	BigDecimal amount2 = new BigDecimal(666.9);
	ClaimListController clc = new ClaimListController();
	User user = new User("Freddie", "123");
	UserListController.getUserList().clear();
	UserListController.getUserList().addUser(user);
	int id = clc.addClaim("name", date, date2, "description",user);
	clc.getClaim(id).addItem(new ExpenseItem("name","Air Fare","description","USD", amount, date, false));

	// Edit expense item when allowed
	ExpenseItem item = clc.getClaim(id).getExpenseItems().get(0);
	item.setName("name2");
	item.setCategory("Parking");
	item.setDescription("description2");
	item.setCurrency("CAD");
	item.setAmount(amount2);
	item.setDate(date2);
	item.setFlag(true);

	// Make sure expense item is updated correctly when allowed
	assertTrue("name not updated", item.getName() == "name2");
	assertTrue("date not updated", item.getDate() != date && item.getDate() == date2);
	assertTrue("category not updated", item.getCategory() == "Parking");
	assertTrue("description not updated", item.getDescription() == "description2");
	assertTrue("amount not updated", item.getAmount() != amount && item.getAmount() == amount2);
	assertTrue("currency not updated", item.getCurrency() == "CAD");
	assertTrue("flag not updated", item.getFlag());

	//before editing, call this function to check if allowed
	clc.getClaim(id).setStatus("Submitted");
	assertFalse(clc.getClaim(id).editable());		
}
```  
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
```java
public void testdeleteExpense() throws AlreadyExistsException {
	Date date = new Date();
	BigDecimal amount = new BigDecimal(45.50);
	Date date1 = new Date();
	Date date2 = new Date();
	User user = new User("name", "123");
	ExpenseItem expense = new ExpenseItem("name","","description","USD",amount,date, false);
	Claim claim = new Claim("Claim",date1,date2,"description", user,2);
		
	claim.addItem(expense);
	assertTrue("Expense was not added to expense list", 
			claim.getExpenseItems().size() > 0 && claim.getExpenseItems().contains(expense));
		
	claim.removeItem(0);
	assertTrue("Expense was not removed from expense list", 
			claim.getExpenseItems().size() == 0 && !claim.getExpenseItems().contains(expense));
}
```  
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
```java
public void testaddItemLocation() throws ParseException{
	//get a fake location to add (earlier tests are testing the ability to get the test properly
	Location loc = new Location("dummyprovider");
	loc.setLatitude(20.3);
	loc.setLongitude(52.6);
	Date d1 = format.parse("01-02-1232");
	ExpenseItem item = new ExpenseItem("item", "Ground Transport", "Fun","USD",new BigDecimal(123), d1,false);
		
	item.setlocation(loc);
	
	assertTrue(item.getlocation().equals(loc));
}
```  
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
```java
public void testExpenseOrder() throws AlreadyExistsException{
	Date date5 = new Date();
	Date date4 = new Date();
	User user = new User("name", "123");
	Claim claim = new Claim("Claim",date5,date4,"description", user,2);;
	Date date1 = new Date();
	BigDecimal amount1 = new BigDecimal(45.50);
	Date date2 = new Date();
	BigDecimal amount2 = new BigDecimal(600.34);
	Date date3 = new Date();
	BigDecimal amount3 = new BigDecimal(12.45);
	ExpenseItem expenseItem1 = new ExpenseItem("name1","","description1","USD",amount1,date1, false);
	ExpenseItem expenseItem2 = new ExpenseItem("name2","","description2","USD",amount2,date2, false);
	ExpenseItem expenseItem3 = new ExpenseItem("name3","","description3","USD",amount3,date3, false);
	claim.addItem(expenseItem1);
	claim.addItem(expenseItem2);
	claim.addItem(expenseItem3);
		
	assertEquals("not in order of entry",expenseItem1,claim.getExpenseItems().get(0));
	assertEquals("not in order of entry",expenseItem2,claim.getExpenseItems().get(1));
	assertEquals("not in order of entry",expenseItem3,claim.getExpenseItems().get(2));
}
```   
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
```java
	public void testImage() throws ParseException, AlreadyExistsException{
		try {
			ESClient esClient = new ESClient();
			String fileContent ="Test file content";
			//create a test file
			String folder = Environment.getExternalStorageDirectory()
					.getAbsolutePath() + "/tmp";
			File folderF = new File(folder);
			if (!folderF.exists()) {
				folderF.mkdir();
			}		
			String testFilePath = folder + "/"+ String.valueOf(System.currentTimeMillis()) + ".txt";
			PrintWriter writer = new PrintWriter(testFilePath, "UTF-8");
			writer.println(fileContent);
			writer.close();
			
			//open the newly created test file
			File testFile = new File(testFilePath);
			long originalFileLength = testFile.length();

			
			//save the newly created test file on server
			URI uri = esClient.saveImageFileToServer(testFile);
			assertTrue("Server down",uri!=null);
			
			File file = esClient.loadImageFileFromServer(uri);
			ExpenseItem expenseItem = new ExpenseItem("name","Air Fare","description","USD", new BigDecimal(66.69), new Date(), false);
			expenseItem.setUri(uri);
			assertEquals("The image was not saved to the expense item",expenseItem.getUri(), uri);	
			expenseItem.setUri(null);
			assertEquals("The image has been deleted",expenseItem.getUri(), null);	
			
		}catch (Exception e) {
			fail("Server down");
		}
	}
```  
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
```java
public void testSaveImageAndLoadingImage(){
	try {
		ESClient esClient = new ESClient();
		String fileContent ="Test file content";
		//create a test file
		String folder = Environment.getExternalStorageDirectory().getAbsolutePath() + "/tmp";
		File folderF = new File(folder);
		if (!folderF.exists()) {
			folderF.mkdir();
		}		
		String testFilePath = folder + "/"+ String.valueOf(System.currentTimeMillis()) + ".txt";
		PrintWriter writer = new PrintWriter(testFilePath, "UTF-8");
		writer.println(fileContent);
		writer.close();
			
		//open the newly created test file
		File testFile = new File(testFilePath);
		long originalFileLength = testFile.length();

		
		//save the newly created test file on server
		URI uri = esClient.saveImageFileToServer(testFile);
		assertTrue("Server down",uri!=null);
		
		File file = esClient.loadImageFileFromServer(uri);
		assertEquals("loaded file's file length doesn't match the original file length",originalFileLength, file.length());	
			
	}catch (Exception e) {
		fail("Server down");
	}
}
```  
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
```java
	public void testImage() throws ParseException, AlreadyExistsException{
		try {
			ESClient esClient = new ESClient();
			String fileContent ="Test file content";
			//create a test file
			String folder = Environment.getExternalStorageDirectory()
					.getAbsolutePath() + "/tmp";
			File folderF = new File(folder);
			if (!folderF.exists()) {
				folderF.mkdir();
			}		
			String testFilePath = folder + "/"+ String.valueOf(System.currentTimeMillis()) + ".txt";
			PrintWriter writer = new PrintWriter(testFilePath, "UTF-8");
			writer.println(fileContent);
			writer.close();
			
			//open the newly created test file
			File testFile = new File(testFilePath);
			long originalFileLength = testFile.length();

			
			//save the newly created test file on server
			URI uri = esClient.saveImageFileToServer(testFile);
			assertTrue("Server down",uri!=null);
			
			File file = esClient.loadImageFileFromServer(uri);
			ExpenseItem expenseItem = new ExpenseItem("name","Air Fare","description","USD", new BigDecimal(66.69), new Date(), false);
			expenseItem.setUri(uri);
			assertEquals("The image was not saved to the expense item",expenseItem.getUri(), uri);	
			expenseItem.setUri(null);
			assertEquals("The image has been deleted",expenseItem.getUri(), null);	
			
		}catch (Exception e) {
			fail("Server down");
		}
	}
```  
**Use Case Name**: Retaking photograph of a receipt  
**Participating Actors**: Claimant  
**Goal**: be able to retake the photo of the receipt   
**Trigger**: Claimant presses the photo button while adding/editing an expense item
**Precondition**: Claimant is adding/editing an expense item, and there is already a photo added under the current expense item  
**Postcondition**: The existing photo is removed. Re-assign the ImageButton's onclick listener from viewing photo to taking photo  
**Basic Flow**:
1. User clicks on image  
2. User is taken to camera app and takes new picture  
3. The existing photo is deleted and the new one takes its place  
4. User finishes adding/editing expense item  

#####[US06.04.01]  
```java
	public void testImageSize() throws ParseException, AlreadyExistsException{
		try {
			ESClient esClient = new ESClient();
			String fileContent ="Test file content";
			//create a test file
			String folder = Environment.getExternalStorageDirectory()
					.getAbsolutePath() + "/tmp";
			File folderF = new File(folder);
			if (!folderF.exists()) {
				folderF.mkdir();
			}		
			String testFilePath = folder + "/"+ String.valueOf(System.currentTimeMillis()) + ".txt";
			PrintWriter writer = new PrintWriter(testFilePath, "UTF-8");
			writer.println(fileContent);
			writer.close();
				
			//open the newly created test file
			File testFile = new File(testFilePath);
			long originalFileLength = testFile.length();

				
			//save the newly created test file on server
			URI uri = esClient.saveImageFileToServer(testFile);
			assertTrue("Server down",uri!=null);
			
			File file = esClient.loadImageFileFromServer(uri);
			Bitmap bitmap = BitmapFactory.decodeFile(file.toString());
			assertTrue("The size of the file is greater than 65536 bytes", file.length() < 65536) ;
			assertEquals("loaded file's file length doesn't match the original file length",originalFileLength, file.length());	
				
		}catch (Exception e) {
			fail("Server down");
		}	
	}
  
```  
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
```java
public void testSubmitStatus() throws AlreadyExistsException {
	// Make new claim and add to claims list
	ClaimListController claimList = new ClaimListController();
	Date date1 = new Date();
	Date date2 = new Date();

	int id = claimList.addClaim("name1",  date1, date2, "description1", new User("Megan", "123"));
	// Set status to submitted
	claimList.getClaim(id).setStatus("Submitted");
	assertTrue("Status was not changed to submitted", claimList.getClaim(id).getStatus() == "Submitted");

	// Select the claim via controller
	claimList.getClaim(id);
	assertFalse("Not supposed to be able to edit submitted status", claimList.getClaim(id).editable());

}
```   
**Use Case Name**: SubmitStatus  
**Participating Actors**: Claimant   
**Goal**: Claimant submits a claim  
**Trigger**: Claimant chooses the submit claim option  
**Precondition**: Claimant has selected a claim (not in submitted status) and is viewing the claim page  
**Postcondition**: Selected claim's status is set to "Submitted"   
**Basic Flow**:    
1. System displays details of the claim  
2. Claimant selects the submit claim option from the menu  
3. System updates the claim in the list of expense items and returns back to the list of expense claims, and adds claim to an approver's claim list.

#####[US07.02.01]  
```java
public void testIncompleteClaim() throws AlreadyExistsException {
	// Start ClaimActivity, should be blank since its a new claim
	AddClaimActivity activity = startAddClaimActivity();
	ClaimListController claimList = new ClaimListController();
	Date date1 = new Date();
	Date date2 = new Date();
	String Username = activity.getIntent().getExtras().getString("username");
	User user = UserListController.getUserList().getUser(Username);
	int id1 = claimList.addClaim("name1",  date1, date2, null,user);

	//claim should not have been created because field missing
	assertTrue("Missing description still creates claim", claimList.getClaim(id1).getDescription() == null);
			
	int id2 = claimList.addClaim("name1",  null, date2, "description",user);

	//claim should not have been created because field missing
	assertTrue("Missing start date still creates claim", claimList.getClaim(id2).getStartDate() == null);
			
	int id3 = claimList.addClaim(null,  date1, date2, "description",user);

	//claim should not have been created because field missing
	assertTrue("Missing name still creates claim", claimList.getClaim(id3).getName() == null);
			
	int id4 = claimList.addClaim("name1",  date1, null, "description",user);

	//claim should not have been created because field missing
	assertTrue("Missing end date still creates claim", claimList.getClaim(id4).getEndDate() == null);
}
```
**Use Case Name**: IncompleteClaimPrompt  
**Participating Actors**: Claimant   
**Goal**: Claimant submits a claim  
**Trigger**: Claimant chooses the submit claim option  
**Precondition**: Claimant has selected a claim (not in "Submitted" or "Approved" status) and is viewing the claim page with some of the field values missing  
**Postcondition**: Prompt is shown  
**Basic Flow**:    
1. System displays details of the claim with missing field values  
2. Claimant selects the submit option  
3. System warns Claimant that there are missing field values  
4. Claimant can decide to continue with the submission, or cancel the submission    

#####[US07.03.01]  
```java
public void testReturnedStatus() throws AlreadyExistsException, NotAllowedException, MissingItemException {
	// Make new claim and add to claims list
	Date date1 = new Date();
	Date date2 = new Date();
	ClaimListController claimList = new ClaimListController();
	claimList.clear();
	UserListController.getUserList().clear();
	User c = new User("Megan", "123");
	User a = new User("Sarah", "123");
	UserListController.getUserList().addUser(a);
	UserListController.getUserList().addUser(c);
	int id = claimList.addClaim("name1",  date1, date2, "description1", c);
	Claim claim = claimList.getClaim(id);

	// Make sure claim is in submitted status
	claim.setStatus("Submitted");
	claim.addComment("comment");
	assertTrue("Status was not changed to submitted", claim.getStatus() == "Submitted");

	// Set status to returned
	claimList.getClaim(id).returnClaim("Sarah");
	assertTrue("Status was not changed to returned", claimList.getClaim(id).getStatus().equals("Returned"));

	// editing allowed
	assertTrue(claimList.getClaim(id).editable());
}
```  
**Use Case Name**: ReturnedStatus  
**Participating Actors**: Claimant   
**Goal**: Claimant edits a returned claim  
**Trigger**: Claimant selects edit option   
**Precondition**: Claimant is viewing the claim page, and selected claim is in "Returned" status  
**Postcondition**: Selected claim is updated  
**Basic Flow**:    
1. System displays details of the claim  
2. Claimant edits field values and presses done   
3. System updates the claim in the list of expense items and returns back to the list of expense claims   

#####[US07.04.01]  
```java
public void testApprovedStatus() throws AlreadyExistsException, MissingItemException, NotAllowedException {
	// Make new claim and add to claims list
	Date date1 = new Date();
	Date date2 = new Date();
	ClaimListController claimList = new ClaimListController();
	claimList.clear();
	UserListController.getUserList().clear();
	User c = new User("Megan", "123");
	User a = new User("Sarah", "123");
	UserListController.getUserList().addUser(a);
	UserListController.getUserList().addUser(c);
	int id = claimList.addClaim("name1",  date1, date2, "description1", c);
	Claim claim = claimList.getClaim(id);

	// Make sure claim is in submitted status
	claim.setStatus("Submitted");
	claim.addComment("comment");
	assertTrue("Status was not changed to submitted", claim.getStatus() == "Submitted");

	// Set status to approved
	claim.approveClaim("Sarah");
	assertTrue("Status was not changed to approved", claim.getStatus() == "Approved");

	assertFalse(claim.editable());
}
```  
**Use Case Name**: ApprovedStatus  
**Participating Actors**: Claimant   
**Goal**: Claimant views a approved claim which he can't edit    
**Trigger**: Claimant selects edit option  
**Precondition**: Claimant is viewing the claim page and selected claim is in "Approved" status  
**Postcondition**: N/A  
**Basic Flow**:    
1. System displays details of the claim  
2. Claimant tries to select edit option  
3. System prompts user that editing is unavailable   

#####[US07.05.01]  
```java
public void testApproverComments() throws ParseException, AlreadyExistsException, NotAllowedException, MissingItemException {
	SeeCommentsActivity activity = startApproverItemActivity();
	
	ListView commentView = (ListView) activity.findViewById(R.id.listViewComments);
	ViewAsserts.assertOnScreen(activity.getWindow().getDecorView(),commentView);
		
	String s1 = (String) commentView.getAdapter().getItem(0);
	String s2 = (String) commentView.getAdapter().getItem(1);
			
	//check the order
	assertEquals(s1, "comment2");
	assertEquals(s2, "comment1");
			
	TextView approver = (TextView) activity.findViewById(R.id.textSeeCommentsApprovers);
	ViewAsserts.assertOnScreen(activity.getWindow().getDecorView(), approver);
	assertEquals(approver.getText().toString(), "Approver: Sarah");
			
}
```  
**Use Case Name**: ApproverComments  
**Participating Actors**: Claimant   
**Goal**: Claimant views the approver and their comments of a claim in "Approved" status  
**Trigger**: Claimant selects the see comments option  
**Precondition**: Claimant is viewing the claim page and selected claim is in "Approved" status  
**Postcondition**: Claim approver and their comments are obtained  
**Basic Flow**:    
1. System displays details of the claim  
2. Claimant selects the see comments option from the menu on the claim info page  
3. System outputs approver info and comments for that claim    

###Expense Claims / Approval   
#####[US08.01.01, US08.02.01]  
```java
public void testApproverClaimList() throws ParseException, AlreadyExistsException{
	ApproverListActivity activity = startApproverItemActivity();
		
	ListView claimView = (ListView) activity.findViewById(R.id.listApproverClaimList);
	ViewAsserts.assertOnScreen(activity.getWindow().getDecorView(),claimView);
		
	//check that the first item is the first entered and check that all the needed elements are there
	String s1 = (String) claimView.getAdapter().getItem(0);
	assertEquals(s1, "[01/01/1200] Freddie - Submitted");
		
	String s2 = (String) claimView.getAdapter().getItem(1);
	assertEquals(s2, "[01/01/1300] Freddie - Submitted");
		
	String s3 = (String) claimView.getAdapter().getItem(2);
	assertEquals(s3, "[01/01/1400] Freddie - Submitted");
}
```  
**Use Case Name**: ViewApprovingClaim  
**Participating Actors**: Approver  
**Goal**: Approver can see the list of submitted claims   
**Trigger**: Approver clicks on submitted claims tab    
**Precondition**: Approver has chosen to view the Approver's Claims  
**Postcondition**: N/A 
**Basic Flow**:  
1. Claimant views the list of submitted claims by clicking on the submitted claim tab, sorted in order of oldest to newest  

#####[US08.03.01]  
```java
public void testclaimUI() throws ParseException, AlreadyExistsException {
	ApproverClaimActivity activity = startApproverActivity();
	TextView nameView = (TextView) activity.findViewById(R.id.textApproverClaimName);
	ViewAsserts.assertOnScreen(activity.getWindow().getDecorView(),nameView);
	assertTrue(nameView.getText().toString().equals("name - In Progress"));
		
	TextView dateView = (TextView) activity.findViewById(R.id.textApproverStarttoEndDate);
	ViewAsserts.assertOnScreen(activity.getWindow().getDecorView(),dateView);
	assertEquals(dateView.getText().toString(),"01/01/1232 - 01/01/2134");
		
	TextView descriptionView = (TextView) activity.findViewById(R.id.textApproverClaimDescription);
	ViewAsserts.assertOnScreen(activity.getWindow().getDecorView(),descriptionView);
	assertTrue(descriptionView.getText().toString().equals("desc"));
		
	TextView totalSumView = (TextView) activity.findViewById(R.id.textViewApproverTotal);
	ViewAsserts.assertOnScreen(activity.getWindow().getDecorView(),totalSumView);
	assertEquals(totalSumView.getText().toString(),"36 USD");
		
	ListView itemView = (ListView) activity.findViewById(R.id.listApproverlistExpenseItems);
	ViewAsserts.assertOnScreen(activity.getWindow().getDecorView(),itemView);
		
	//check that the first item is the first entered
	View view1 = itemView.getAdapter().getView(0, null, null);
	TextView tv1 = (TextView) view1.findViewById(R.id.txt);	
	ImageView i1 = (ImageView) view1.findViewById(R.id.img);
	assertEquals(i1.getTag(), R.drawable.none);
	assertEquals(tv1.getText().toString(), "[01/01/1232] name\n - 12 USD\ndescription");
	//"["+getStringDate()+"] "+name+"\n"+category+" - "+Amount+" "+Currency+"\n"+description;
		
	//check that the second item is the second entered
	View view2 = itemView.getAdapter().getView(1, null, null);
	TextView tv2 = (TextView) view2.findViewById(R.id.txt);	
	ImageView i2 = (ImageView) view2.findViewById(R.id.img);
	assertEquals(i2.getTag(), R.drawable.receipt);
	assertEquals(tv2.getText().toString(), "[01/01/1232] name2\n - 12 USD\ndescription");
		
	//check that the third item is the third entered
	View view3 = itemView.getAdapter().getView(2, null, null);
	TextView tv3 = (TextView) view3.findViewById(R.id.txt);	
	ImageView i3 = (ImageView) view3.findViewById(R.id.img);
	assertEquals(i3.getTag(), R.drawable.none);
	assertEquals(tv3.getText().toString(), "[01/01/1232] name3\n - 12 USD\ndescription");
}
```  
**Use Case Name**: View Approver Claim Info  
**Participating Actors**: Approver  
**Goal**: Approver views the info about a submitted claim  
**Trigger**: Approver clicks on a claim from the submitted Claim Page  
**Precondition**: Approver has chosen to view the Approver's Claims     
**Postcondition**: System opens the approver claim info page     
**Basic Flow**:  
1.      Claimant clicks a Claim from the Claim Page  
2.	System opens Claim page displaying the necessary information  

#####[US08.04.01]
`See US08.03.01 test case`  
**Use Case Name**: View Approver Claim Expense Items  
**Participating Actors**: Approver  
**Goal**: Approver can see the list of submitted claims   
**Trigger**: Approver clicks on submitted claims tab    
**Precondition**: Approver has chosen to view the Approver's Claims  
**Postcondition**: N/A 
**Basic Flow**:  
1. Approver clicks a submitted claim  
2. System takes approver to approver claim info page  
3. Approver can see all expense items related to the submitted claim  

#####[US08.05.01]  
`See test for US06.02.01 same activty is used so no new test is needed`  
**Use Case Name**: OpenPhotoItem  
**Participating Actors**: Approver  
**Goal**: Approver opens photo  
**Trigger**: Approver clicks on an expense item from the Claim Page  
**Precondition**: Approver has chosen to view the Approver's Claims and has a chosen a claim from the claim list  
**Postcondition**: N/A   
**Basic Flow**:  
1. Approver clicks an expense item from the Claim Page  
2. System opens approver expense item page with all the summary info of the expense item  
3. Approver clicks on the photo displayed on the approver expense item page    
4. System opens page with the enlarged photo  
#####[US08.06.01]  
```java
public void testaddComment() throws ParseException, AlreadyExistsException {
	String name = "Sarah";
	ClaimListController claimListController = new ClaimListController();
	User user = new User(name, "123");
	UserListController.getUserList().addUser(user);
	Date d1 = format.parse("01-02-1233");
	Date d2 = format.parse("01-02-2134");
	int id =claimListController.addClaim("c1", d1, d2, "Blah", user);
	claimListController.getClaim(id).setStatus("Submitted");
	claimListController.getClaim(id).addComment("Great");
	assertEquals("comment got set", claimListController.getClaim(id).getComment().get(0), "Great");		
}
```  
**Use Case Name**: AddComment  
**Participating Actors**: Approver  
**Goal**: Approver adds a comment  
**Trigger**: Approver clicks the "Add Comment" button on the claim page  
**Precondition**: Approver has navigated to the desired approver claim page  
**Postcondition**: Claim gets a comment  
**Basic Flow**:   
1. Approver clicks "Add Comment" button on the claim page  
2. System opens dialog to enter comment   
3. Approver enters comments and clicks add  
4. System adds comment to Claim  

#####[US08.07.01]  
```java
public void testapproveClaim() throws ParseException, AlreadyExistsException {
	String n = "leah";
	String name = "Sarah";
	ClaimListController claimListController = new ClaimListController();
	UserListController.getUserList().clear();
	User user = new User(name, "123");
	User approver = new User(n, "123");
	UserListController.getUserList().addUser(user);
	UserListController.getUserList().addUser(approver);
	Date d1 = format.parse("01-02-1233");
	Date d2 = format.parse("01-02-2134");
	int id = claimListController.addClaim("c1", d1, d2, "Blah", user);
	claimListController.getClaim(id).setStatus("Submitted");
	boolean thrown2 = false;
	try
	{
		claimListController.getClaim(id).approveClaim(n);
	} catch (NotAllowedException e)
	{
	} catch (MissingItemException e)
	{
		thrown2 = true;
	}
	assertTrue(thrown2);
	thrown2 = false;
	claimListController.getClaim(id).addComment("yay");
	try
	{
		claimListController.getClaim(id).approveClaim(n);
	} catch (NotAllowedException e) {
		//if the user tries to approve their own claim
	} catch (MissingItemException e) {
		thrown2 = true;
	}
	assertFalse(thrown2);
	assertTrue("Status = Approved?",claimListController.getClaim(id).getStatus().equals("Approved"));
	assertTrue("Name is set?",claimListController.getClaim(id).getApprover().getUserName().equals(n));
}
```  
**Use Case Name**: ReturnClaim  
**Participating Actors**: Approver   
**Goal**: Returning a claim  
**Trigger**: Approver clicks the "return claim" button on a claim page  
**Precondition**: Approver has navigated to the desired claim page and has added a comment  
**Postcondition**: Claim gets Returned  
**Basic Flow**:  
1. Approver clicks "Return Claim" Button  
2. System opens a confirmation box  
3. Approver confirms return    
4. System returns Claim to Claimant's Claims. System changes Claim Status to "Returned". System adds Approver user name as the approver   
**Exceptions**:  
1. Approver is also Claimant  
1.1. Error Message, cannot approve own claim  
1.2. System returns to Claim Page  
3. Approver Clicks cancel  
3.1. System returns to Claim Page  

#####[US08.08.01]   
```java
public void testreturnClaim() throws ParseException, AlreadyExistsException {
	ClaimListController claimListController = new ClaimListController();
	claimListController.clear();
	String name = "Sarah";
	User approver = new User("Leah", "123");
	User user = new User(name, "123");
	UserListController.getUserList().clear();
	UserListController.getUserList().addUser(user);
	UserListController.getUserList().addUser(approver);
	Date d1 = format.parse("01-02-1233");
	Date d2 = format.parse("01-02-2134");
	int id = claimListController.addClaim("c1", d1, d2, "Blah", user);
	claimListController.getClaim(id).setStatus("Submitted");
	boolean thrown2 = false;
	try
	{
		claimListController.getClaim(id).returnClaim(approver.getUserName());
	} catch (NotAllowedException e) {
		//if the user tries to approve their own claim
	} catch (MissingItemException e) {
		thrown2 = true;
	}
	assertTrue(thrown2);
	thrown2 = false;
	claimListController.getClaim(id).addComment("yay");
	try
	{
		claimListController.getClaim(id).returnClaim(approver.getUserName());
	} catch (NotAllowedException e) {
		//if the user tries to approve their own claim
	} catch (MissingItemException e) {
		thrown2 = true;
	}
	assertFalse(thrown2);
	assertTrue("Status = returned?",claimListController.getClaim(id).getStatus().equals("Returned"));
	assertTrue("Name is set?", claimListController.getClaim(id).getApprover().getUserName().equals(approver.getUserName()));
}
```  
**Use Case Name**: ApproveClaim  
**Participating Actors**: Approver  
**Goal**: Approving a claim  
**Trigger**: Approver clicks the "approve claim" button on a claim page  
**Precondition**: Approver has navigated to the desired claim page and has added a comment  
**Postcondition**: Claim gets Approved  
**Basic Flow**:  
1. Approver clicks "Approve Claim" Button  
2. System opens a confirmation box  
3. Approver confirms approval  
4. System returns Claim to Claimant's Claims as approved. System changes Claim Status to "Approved". System adds Approver user name as the approver  
**Exceptions**:  
1. Approver is also Claimant  
1.1. Error Message, cannot approve own claim  
1.2. System returns to Claim Page 
3.User Clicks cancel  
3.1. System returns to Claim Page  

#####[US08.09.01]  
```java
public void testrestrictions() throws ParseException,  AlreadyExistsException{
	boolean thrown1 = false;
	boolean thrown2 = false;
	String approver = "Sarah";
	User user = new User(approver, "123");
	ClaimListController claimListController = new ClaimListController();
	Date d1 = format.parse("01-02-1233");
	Date d2 = format.parse("01-02-2134");
	claimListController.addClaim("c1", d1, d2, "Blah", user);
	claimListController.getClaim(0).setStatus("Submitted");
	try {
		claimListController.getClaim(0).returnClaim(approver);
	} catch (NotAllowedException e) {
		thrown1 = true;
	} catch (MissingItemException e)
	{
		//this just happens if comment is missing and is not relevant to this test
	}
	try {
		claimListController.getClaim(0).approveClaim(approver);;
	} catch (NotAllowedException e) {
		thrown2 = true;
	} catch (MissingItemException e)
	{
		//this just happens if comment is missing and is not relevant to this test
	}
	assertTrue("exception thrown", thrown1);
	assertTrue("exception thrown", thrown2);
}
```  
**Use Case Name**: CannotApproveOwnClaim  
**Participating Actors**: Approver  
**Goal**: Approver is not allowed to approve/return their own claims  
**Trigger**: Approver clicks the approve or edit claim button on a claim page or tries to add a comment  
**Precondition**: Approver has navigated to the desired claim page  
**Postcondition**: N/A  
**Basic Flow**:  
1. Approver clicks add comment, approve, or edit Button  
2. System toasts that you cannot comment, approve, or edit your own claim    
Approver user name as the approver  

###Expense Claims / Offline  
#####[US09.01.01]
**Use Case Name**: OfflineClaim  
**Participating Actors**: Claimant  
**Goal**: Making offline claims   
**Trigger**: The claimant has no internet connection and chooses the option to work offline  
**Precondition**: Claimant has no internet, and has previously made an account  
**Postcondition**: Claim/Expense item is saved locally and will be uploaded once user chooses to save after getting an internet connection  
**Basic Flow**:  
1. Claimant logs into account and adds claim/expense items etc...  
2. Claimant uses save button in menu  
3. System information is saved locally  
4. Claimant goes back online and uses save button in menu   
5. System saves the updated information to the server   

###Geolocation
#####[US10.01.01]   
```java
public void testaddHomeLocation(){
	//get a fake location to add (earlier tests are testing the ability to get the location properly
	Location loc = new Location("dummyprovider");
	loc.setLatitude(20.3);
	loc.setLongitude(52.6);
		
	User user = new User("Sarah", "132");
	user.setLocation(loc);
		
	assertTrue(user.getLocation().equals(loc));
}
```  
**Use Case Name**: setHomeGeolocation  
**Participating Actors**: Claimant  
**Goal**: Claimant is able to set a home geolocation in the app.  
**Trigger**: User presses add geolocation     
**Precondition**: User is creating an account     
**Postcondition**: A geolocation is added as a home location to the newly created user     
**Basic Flow**:  
1. System asks user to add a location remotely or using GPS  
2. User selects a location remotely from a map, or uses the GPS coordinates  
3. System saves the location to the user when user is created 
**Exceptions**:  
3. Claimant has no internet when creating a user  
3.1. Claimant cannot create a new user when there is no internet connection  

#####[US10.02.01]  
```java
public void testgetRemoteLocation(){
Location loc = new Location("dummyprovider");
		loc.setLatitude(20.3);
		loc.setLongitude(52.6);
		User user = new User("Megan", "132");
		user.setLocation(loc);
		Location loc2 = new Location("dummyprovider");
		loc2.setLatitude(20.3);
		loc2.setLongitude(52.6);
		Date d1 = format.parse("01-02-1232");
		ExpenseItem item = new ExpenseItem("item", "Ground Transport", "Fun","USD",new BigDecimal(123), d1,false);
		item.setlocation(loc2);
		ExpenseItem item2 = new ExpenseItem("item", "Ground Transport", "Fun","USD",new BigDecimal(123), d1,false);
		item2.setlocation(loc2);
		assertTrue("The home location was not set",user.getLocation().equals(loc));
		Claim claim = new Claim("Megan", d1, d1, "Description", user, 0);
		claim.addItem(item);
		claim.addItem(item2);
		Location loc4 = new Location("dummyprovider");
		loc4.setLatitude(20.3);
		loc4.setLongitude(52.6);
		//mandatory
		Destination destination = new Destination("destination", "desc", loc4);
		claim.addDestination(destination);
		assertEquals("The item locations and destination locations were not set",claim.getLocations().size(), 3);
		
	}

}  
  
```  
**Use Case Name**: SpecifyGeolocation  
**Participating Actors**: Claimant  
**Goal**: Claimant is able to specify a geolocation either by GPS or by manually using a map.  
**Trigger**:  User selects add geolocation when creating a new account  
**Precondition**:  User is creating an account and has internet connection  
**Postcondition**:  User has a location associated to it  
**Basic Flow**:  
1. System asks user to add a location remotely or using GPS  
2. User selects a location remotely from a map, or uses the GPS coordinates  
&nbsp;&nbsp;&nbsp;a. choose location remotely  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;i. New activity with a map is opened  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;ii. User long clicks on a location to set that as their location  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;iii. User presses done and is taken back to new account page  
&nbsp;&nbsp;&nbsp;b. choose location using GPS  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;i. system gets coordinates from GPS 
3. System saves the location to the user when user is created  
**Exceptions**:  
2b. Device cannot get GPS  
2b.1. Toast pops up that says a GPS location can not be found  
#####[US10.03.01]  
```java
public void testviewLocations(){
	Location loc = new Location("dummyprovider");
	loc.setLatitude(20.3);
	loc.setLongitude(52.6);
	User user = new User("Sarah", "132");
	user.setLocation(loc);
	assertNotNull("No location in list", user.getLocation());
}
```  
**Use Case Name**: ViewGeolocations  
**Participating Actors**: Claimant  
**Goal**: View all geolocations associated with a user  
**Trigger**: User selects see locations from the claim info page menu  
**Precondition**: User has set locations on a claim  
**Postcondition**: A map showing all the locations of a claim is shown  
**Basic Flow**:  
1. After selecting see locations, the system opens a new activity with a map and all locations  
###Other  

####Login
#####[DC01.01]  
**Use Case Name**: Login  
**Participating Actors**: Claimant  
**Goal**: Claimant logs in to previously created account  
**Trigger**: Claimant opens the app  
**Precondition**: Program is opened  
**Postcondition**: The Claimant object is available to other use cases  
**Basic Flow**:  
1. System displays a prompt for the user name and password  
2. User enters user name, and then password, and presses the 'login' button  
3. System displays the user's claim list by default  
4. User chooses to view their claim list or their approver claim list
5. System retrieves the Claims associated to the Claimant if they choose to manage their own claims, otherwise System retrieves the Claims associated to the Approver. System displays summary info of Claims  
**Exceptions**: <br>
2. No account registered with that user name  
2.1. Prompt to choose a different user name or create a new account 

#####[DC01.02]  
**Use Case Name**: AddAccount  
**Participating Actors**: Claimant  
**Goal**: Claimant creates a new account  
**Trigger**: Claimant clicks the 'create new account' button  
**Precondition**: Claimant has opened the app, and wants to make a new account  
**Postcondition**: New Claimant account gets created  
**Basic Flow**:  
1. System opens page with blank field for username and password   
2. Claimant enters a username enters a password. Then presses the 'Done' button   
3. System proceeds to claim list page  
**Exceptions**:  
2.username entered is already in use for another account  
2.1.Prompt to choose a different email address  

####Email Claim
#####[DC02-001]  
**Use Case Name**: EmailClaim  
**Participating Actors**: Claimant  
**Goal**: Claimant emails a claim  
**Trigger**: Claimant chooses the "email claim" option on the Claim page  
**Precondition**: Claimant has navigated to the desired Claim page  
**Postcondition**: Claim information gets emailed  
**Basic Flow**:  
1. Claimant chooses the "email Claim" option  
2. System opens page with a blank field for the email address and subject, with an editable field filled out with the Claim information  
3. Claimant enters the email address and subject and clicks done   
4. System sends email to the given email address. System returns to Claim Page  