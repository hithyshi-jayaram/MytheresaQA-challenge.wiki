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







Test Case Challenge
