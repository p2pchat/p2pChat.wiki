## Writing Tests in Android Studio
Android Studio has the [JUnit](https://junit.org/junit5/) testing framework built in. All unit tests are written inside of functions marked with the `@Test` attribute. Here is the example unit test that is included inside of the default Android Studio project: 
![default unit test](https://user-images.githubusercontent.com/12504656/65442509-e330e500-ddf1-11e9-89b4-064899fc3f91.PNG)

Here are the bits of the above code snippet that are the most important:
  * The `@Test` attribute tells Android Studio that this function is a Unit Test. You must add the following declaration at the top of the source file to use this attribute: `import org.junit.Test;`
  * The call to the function `assertEquals()`. This is the function that performs the assertion. It receives two paramters and if they don't match the test fails. It can be used to compare an expected result to an actual result. You must add the following declaration to the top of the source file to use this attribute `import static org.junit.Assert.*;` Some [alternative assert calls](https://junit.org/junit4/javadoc/4.12/org/junit/Assert.html) that you may find useful are as follows:
    * assertEquals()
    * assertNotEquals()
    * assertNull()
    * assertNotNull()
    * fail()
  * The green buttons to the left of `public class ExampleUnitTest {` and `public void addition_isCorrect()`. This can be clicked on to either run all Unit Tests inside of class or run individual unit tests.
    * If you want to run all of the tests in the project you can right-click on the unit testing project in the Project Explorer and then select ![run-all-tests](https://user-images.githubusercontent.com/12504656/65444018-cfd34900-ddf4-11e9-9539-d96123848232.PNG) 
### Adding new tests
Adding tests for an existing method or class could not be easier. Simply move the cursor over the method/class that the unit test should be created for and then press **ctrl+shift+t**. An on-screen wizard will appear to help you create the necessary files for the unit test.
### Continuous Integration
This project has been configured for Continuous Integration with [Circle-CI](https://circleci.com/). The project must be able to be compiled and all unit tests must pass before branches may be merged into master. 