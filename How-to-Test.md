# JUnit 5 and JUnit Jupiter
We are using JUnit 5 as test platform.
For better assertions and matchers we are using [Hamcrest](https://code.google.com/archive/p/hamcrest/wikis/Tutorial.wiki).
Use `assertThat(actual, matcher)` instead of `assertEquals()`.
For mocking classes and interfaces we are using [mockito](http://site.mockito.org/#more).
It allows us to test code without the need to run the whole application.

Import for JUnit Jupiter:
```java
import static org.junit.jupiter.api.Assertions.assertThrows;
```
only requiered if testing Exceptions with `assertThrows()`.

# Hamcrest
imports for Hamcrest:
```java
import static org.hamcrest.MatcherAssert.*;
import static org.hamcrest.Matchers.*;
```
For asserts use `assertThat(actual, matcher)`.

## Matcher
[Matchers](http://hamcrest.org/JavaHamcrest/javadoc/1.3/org/hamcrest/Matchers.html) are used to check the assertion conditons on the actual value.
There are simple matcher like [`is(value)`](http://hamcrest.org/JavaHamcrest/javadoc/1.3/org/hamcrest/Matchers.html#is(T)) or [`equalTo(operand) `](http://hamcrest.org/JavaHamcrest/javadoc/1.3/org/hamcrest/Matchers.html#equalTo(T)) and matcher which combine matchers like [`not(matcher)`](http://hamcrest.org/JavaHamcrest/javadoc/1.3/org/hamcrest/Matchers.html#not(org.hamcrest.Matcher)) or [`allOf(matchers...)`](http://hamcrest.org/JavaHamcrest/javadoc/1.3/org/hamcrest/Matchers.html#allOf(org.hamcrest.Matcher...)).
For a list of matchers see http://hamcrest.org/JavaHamcrest/javadoc/1.3/org/hamcrest/Matchers.html, but that's not all, there many more matchers in sub-packages and you can create matchers your self.

# How to use the TestFramework
The TestFramework can be used by adding `@ExtendWith(FrameworkExtention.class)`.