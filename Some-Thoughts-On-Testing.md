Chris likes to ask 3 questions about completed software:
- Does it work?
- How do you know?
- How do I know?

Those are great questions and a good start but nowhere in there is it stated what it means to "work".

Everyone has some notion in their head what that means, but like any engineering activity, it's full of technical details. One useful activity is to take a 20 line function in code and ask ChatGPT for a list of all the ways that function could be implemented wrong or with errors. Just the categories. You should get about 8 to 10.

- The logic could be wrong. 
- The math could be wrong. 
- The code could might not handle bad input parameters.
- It could return something erroneously.
- There could be edge cases outside of the happy path that arm is handled there can be combinations of inputs that malfunction.
- There could be memory leaks.
- It could work the first time it's called but they're not the second time because of some accidental resistance state.

All of these should probably be tested. And even when you have all of these tests created, there are elements of good and useful tests vs "just tests".

- In theory one should prove that for each test, the test can fail if the code is wrong (testing the tests!).
- Any test that fails ought to clearly tell the user or test executor which test failed and why.
- The test should probably have good doc strings to explain their intention and their design so they can be maintained long term.

For any set of tests someone coming to them ought to know not just that "tests" exist but what the extent functionality and code coverage and failure modes are covered by the test at any one time. One can have a set of tests that looks very extensive but might include a lot of duplication or only focus on one area and users might look and see oh look there are tests and really is most of the absence of tests. Some would argue that no test s are better than 10% of test. Also test need to not be overspecific or overly constrained the code. They should test that the code does what it needs to do not just fitted does what it is doing at the time the test was written.