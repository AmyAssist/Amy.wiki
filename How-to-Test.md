# JUnit 5 and JUnit Jupiter
We are using JUnit 5 as test platform.
For better assertions and matchers we are using [Hamcrest](https://code.google.com/archive/p/hamcrest/wikis/Tutorial.wiki).
Use `assertThat(actual, matcher)` instead of `assertEquals()`.
For mocking classes and interfaces we are using [mockito](http://site.mockito.org/#more).
It allows us to test code without the need to run the whole application.

# How to use the TestFramework
The TestFramework can be used by adding `@ExtendWith(FrameworkExtention.class)`.