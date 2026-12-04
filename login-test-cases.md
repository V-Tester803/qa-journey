# Login Test Cases: saucedemo.com

| ID | Type | Steps | Expected result | Actual result |
| --- | --- | --- | --- | --- |
| TC01 | Positive | Enter standard_user and secret_sauce, click Login | Products page opens |Works correctly |
| TC02 | Negative | Enter standard_user and a wrong password, click Login | Error message- Epic sadface: Username and password do not match any user in this service|Works correctly|
| TC03 | Negative | Enter standard_user and leave password empty, click Login | An error message- Epic sadface: Password is required|Works correctly-error message blocks login|
| TC01 | Positive | Enter standard_user and secret_sauce, click Login | Products page opens |Works correctly- page is open |
| TC04| Negative | leave Username empty and enter password , click Login | Error message Epic sadface: Username is required |Works correctly- Error message blocks login|
| TC05 | Negative | Leave Username empty and Password empty, click Login | Erro message- Epic sadface: Username and password is required |Works correctly- Error message blocks login |
| TC06 | Negative | Enter standard_user (Capitals)and screct_sauce, click Login | Error message- Epic sadface: Username and password do not match any user in this service|Works correctly-Error message blocks login|
| TC07 | Negative | Enter a leading space standard_user and secret_sauce, click Login | Error message-Epic sadface: Username and password do not match any user in this service|Works correctly- Error message blocks login|
| TC08 | Negative | Enter Standard_User and password with leading space, click Login | Error message appears- Epic sadface: Username and password do not match any user in this service|Works correctly- Error message blocks login |
| TC09 | Negative| Enter standard_user and password with special character (%%secret), click Login | Error message-Epic sadface: Username and password do not match any user in this service |Works correctly-Error message blocks access|
| TC10 | Positive | Enter problem_user and a correct password, click Login | Product login page |Fail- problem_user with right password login to the page|
| TC11 | Positive | Enter both field correctly, Click enter instead of Login| Products page opens |Works Correctly-page open sucessfully|
| TC12 | Negative | Login and then logout and try clicking the back button| Error message-Epic sadface: Username and password do not match any user in this service | Works correctly-Error blocks relogin|
| TC13 | Negative | Enter standard_user and password, secret_sauce (Capitals) click Login | Error message appears-Epic sadface: Username and password do not match any user in this service| Works correctly-Error message blocks login|
| TC14 | Negative | Enter standard_user and secret_sauce123, click Login | Error message-Epic sadface: Username and password do not match any user in this service | Works correctly-Error message blocks further login|
| TC15 | Negative | Enter standard_user123 and password, click Login | Error message appears- Epic sadface: Username and password do not match any user in this service |Works correctly-Error message blocks login|