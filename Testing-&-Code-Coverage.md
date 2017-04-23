## How to run our tests?
To run all of our test files you should enter 'mvn test' from the parent directory of the project. 
The result should be success on each one of the modules.

## How do we test the project?
* For checking our project we use **Travis CI** to compile and run our code and tests on every commit. In case of a failure in the build or the tests,m we will get notification about it and a X mark next to the commit message in the GIT.

* We write for each class a JUnit testing file where we check every function in the relevant class and make sure to cover most of the edge case.
For each commit we allow only if all the tests will pass, otherwise the commit gets failure by Travis.

## How do we check Code Coverage?
* We use **Eclemma** for testing our code coverage.
* As we discuss our code coverage percentage will be above **70%**.