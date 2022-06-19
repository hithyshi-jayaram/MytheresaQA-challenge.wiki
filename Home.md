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






Test Case Challenge
