###  Basics
1.How to deal with flaxy tests?

* We can start by writing small test and target one functionality rather than being dependable on the each other. And run the code in order
* Test the code regularly by that we can get how many times test is passed or failed and can separate out the code with flaxy  tests 
* Build a stable environment 
* Separate out all the flaxy tests in the pipeline
* Fix one at a time there by getting to know all the root cause of the flaxy test
* Add debug points, constantly monitor the logs.

2.Let's suppose there is a test pipeline taking about 1 hour to finish, what would you
do to decrease the time of it?
* Caching modules: Use a shared volume that includes the cache
Pre-build “build images” that include all the third-party libraries.
Cache third party packages in a local repository.
* Build only what you need
* Parallel processing
* Build mockups were we can do unit testing without connecting to third party services
* Delete all the old tests with are required for the present pipeline
* Using of fresh images 

3.Imagine you have the possibility to ask software engineers to develop tools for
you that will increase your productivity as full-stack QA, please describe to them
your requirements
Requirements are:
* Most the test suites should be automated 
* Tool should have bug tracking running in the background
* There should be breakpoint to indicate the error but should not stop the automation 
* Reporting should be included
* Project lifecycle, dashboards should be present making it easy to visualize the project health
* Tracking mechanism should be available like who is access the libraries 


### Test Case Challenge
* Verify if a user can log in with a valid username and password.
* Verify if a user cannot log in with an invalid username or password. Check permutation and combinations of this.
* Verify the login button click, on successful positive result the it should be redirect to main screen of the app.
* Verify if the data in password field is either visible as asterisk or bullet signs
* Verify if a user is able to login with a new password only after he/she has changed the password.
* Verify if the login page allows to log in simultaneously with different credentials in a different browser.
* Verify if the font, text color, and color coding of the Login page is as per the standard.
* Verify the login page and all its controls in different browsers
* Verify the time taken to log in with a valid username and password.
* Verify if a user cannot enter the characters more than the specified range in each field (Username and Password) -Positive test
* Verify if a user cannot enter the characters more than the specified range in each field (Username and Password)- Negative Test
* Verify the login page by pressing ‘Back button’ of the browser. It should not allow you to enter into the system once you log out
* Verify the timeout functionality of the login session
*  Verify if the login page fits the mobile screen. The user should not have to scroll the screen.

2.What would you automate and at which layer of the testing pyramid will you place
it?
If we consider the above scenario we do automation for the input fields by giving different combinations of password and username and also for the positive test case. This layer can be placed once we open the link or browser of that particular application which is in the initial stage

