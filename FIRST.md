# F.I.R.S.T principles of testing

1. Fast
2. Isolated/Independent
3. Repeatable
4. Self-validating
5. Thorough

## Fast

The developer shouldn’t hesitate to run the unit tests. Tests should run in a matter of seconds.

## Isolated/Independent

- For any given unit test, for its environment variables or for its setup.
- SHould be divided into three parts according to AAA pattern:
   - Arrange. All the data should be provided to the test when you’re about to run the test and it should not depend on the environment you are running the tests.
   - Act. Invoke the actual method under test.
   - Assert. At any given point, a unit test should only assert one logical outcome, multiple physical assertions can be part of this physical assertion, as long as they all act on the state of the same object.

## Repeatable

- Tests should be repeatable and deterministic, their values shouldn’t change based on being run in different environments.
- Each test should set up its own data and should not depend on any external factors to run its test

## Self-validating

You shouldn’t need to check manually, whether the test passed or not.

## Thorough

- Should cover all the happy paths
- Try covering all the edge cases, where the author would feel the function would fail.
- Test for illegal arguments and variables.
- Test for security and other issues
- Test for large values, what would a large input do their program.
- Should try to cover every use case scenario and not just aim for 100% code coverage.

## Links

- [F.I.R.S.T principles of testing](https://medium.com/@tasdikrahman/f-i-r-s-t-principles-of-testing-1a497acda8d6)