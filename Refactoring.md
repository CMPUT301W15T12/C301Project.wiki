For our first round of refactoring we mostly focused on minimizing duplicate code and simplifying long expressions. Major examples of this include merging the Activities editItemActivity and addItemActivty, and merging the editClaimActivity and the addClaimActivity - by doing this we were able to get rid of multiple duplicate functions. More minor examples of refactoring included taking small pieces of code that were being used on multiple occasions in different places and putting that code in class functions that could be called, making the code much more understandable. 
We did not have any significant Type Checking Errors.
We fixed a couple small Feature Envy bad smells, but did not change some of the others because Moving the Methods would violate our MVC.
We collectively decided during our initial design plan not to fill our code with too many small classes, so a lot of the God Class suggestions were not applicable at this moment, with the amount of time we had remaining to us. Pehaps in future iterations we would be better able to go through the code and change the model roles.


