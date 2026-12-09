# Exploratory session: saucedemo shopping flow

**Charter:** Explore adding, removing and buying items to find anything that breaks or looks wrong.
**Date and time:** 09/12/26 1:32am 
**Account used:** standard_user
*Refresh page* - Items remain in cart after a refresh is carried out
*Login and out of page* Items remain in cart 
*Fill the checkout form with all empty field- System throws an error "First name is required"
*Sort menu* Sorted Z-A, A-Z, High price, Low price all works correctly 
*add and remove items several times* Cart items and counts remains accurate

##Questions
* System clears out personal information page after the browser back buttom is used during checkout
* system allows wrong field postal code as alpherbet, First name as Numbers* during checkout  
* System allows long entries non stop (20+ character) were accepted and checkout was successful 

## Summary

- Areas covered: Sort menu, checkout page, adding product tocart, removing product from cart, logout and login 
- What worked well: All above worked well 
- What I want to check next: Weather the check out form should reject letter on postal code and numbers on first name 
- Biggest risk I noticed: The checkout form accept odd inputs bad data could be displayed on orders