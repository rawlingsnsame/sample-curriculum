# Unit Testing

A unit test checks that a small piece of code, such as a single function, behaves as
expected. A test gives the function some input, runs it, and asserts that the result
matches what it should be. When the assertion holds the test passes, and when it does
not the test fails and points at the problem.

A clear test follows three steps: arrange the inputs and any setup, act by calling the
code under test, and assert on the outcome. Tests should cover the ordinary case and
the awkward ones, such as empty input, a boundary value, or an input that should be
rejected.

Tests are collected into a suite that runs with a single command, so the whole set can
be checked after every change. A suite that runs quickly and reports clearly is one a
developer will actually use, and it gives the confidence to change code without fear of
breaking something silently.
