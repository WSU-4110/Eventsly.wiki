# Overview
Our group used the Jest framework to unit test our JavaScript code, and we used Pytest framework to unit test our Python code.

We chose the Jest framework as it a commonly recommended framework for testing JavaScript. This framework also was designed by FaceBook and runs tests in parallel, which makes it faster for us to run more tests as our project scales.

We chose the Pytest framework because it is a simple framework that is easy to use, yet scales well. This framework is also recommended by the Flask documentation - the framework that our web application is built with.
We also used a tool called 'coverage' to measure code coverage for our Python code.

## Unit Tests
### Code Coverage
Found on `project/build` branch.

![](https://github.com/WSU-4110/Eventsly/blob/master/codeCoverage.png)

We created unit tests to test various routes for our application. We also used the 'coverage' tool to exclude code that cannot be tested such as application configuration and application logs.

