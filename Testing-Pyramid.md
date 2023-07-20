# Testing Pyramid

<img src="https://user-images.githubusercontent.com/18613713/254829769-fc8cc6aa-9e7e-4d89-a41a-800c5bc80751.png" alt="testing-pyramid-and-testing-cone" width="700">

The Ice Cream Cone anti-pattern on the right demonstrates the overall of the manual tests that shouldn't happen.

It's better to keep the ratio of kinds of tests as described on the left approach, The Testing Pyramid pattern.


<img src="https://user-images.githubusercontent.com/18613713/254830044-c0dce3f7-5142-45af-9d99-eb2711520ba3.png" alt="testing-honeycomp" width="400">

The Testing Honeycomb pattern is another idea of how to organize the tests on your project.

## Hourglass Anti-Pattern

The hourglass comprises many end-to-end tests and many unit tests, but few integration tests. It isn’t quite as bad as the ice-cream cone, but it still results in too many end-to-end test failures, that could have been caught more quickly and more easily using a suite of medium-scope tests.

<img src="https://user-images.githubusercontent.com/18613713/254867041-36bc2653-8bec-40b3-9d8b-4015383dcdc8.jpg" alt="Test Hourglass">

## _Links_

- [Testing is Good. Pyramids are Bad. Ice Cream Cones are the Worst](https://medium.com/@fistsOfReason/testing-is-good-pyramids-are-bad-ice-cream-cones-are-the-worst-ad94b9b2f05f)
- [Unit, Integration and End-To-End Tests - Finding the Right Balance](https://codeahoy.com/2016/07/05/unit-integration-and-end-to-end-tests-finding-the-right-balance/)