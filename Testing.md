### :warning: IN-PROGRESS :warning:
***

The Adapt authoring tool comes with a suite of unit tests for all core modules for the purpose of regression testing.

# Testing the front-end

## Test cases
You can find a number of test suites for testing the front-end application in our [documentation repository](https://github.com/adaptlearning/documentation/tree/master/02_authoring_tool/08_test_cases).

# Testing the back-end

We use the [Mocha](https://mochajs.org/) framework for the back-end tests. You'll find these in the `test/` folder in the root of the main authoring tool directory.

### Testing SMTP

If you don't have an SMTP server set up, [Ethereal mail](https://ethereal.email/) is a recommended solution for development purposes.