# Writing Tests in Android Studio
## Unit Tests
We will be using the [Truth](https://truth.dev/) framework for unit testing. We chose this framework over Android Studio's default unit testing framework because Truth allows for more human readable assertions and are easier to write with intelligent code completion. All Truth assertions start with the function `assertThat()`. Here is a screenshot of the example unit test included with the repository:

![ExampleUnitTest](https://user-images.githubusercontent.com/12504656/66326437-961f3980-e8ee-11e9-8a5f-5febd19f2d96.PNG)

Here are the bits of the above code snippet that are the most important:
  * The `@Test` attribute tells Android Studio that this function is a Unit Test. You must add the following declaration at the top of the source file to use this attribute: `import org.junit.Test;`
  * The call to the function `assertThat()`. By chaining functions to the result of this function call one creates an assertion. All assertions inside of a unit test must be true for a test to pass. 
  * The green buttons to the left of `public class ExampleUnitTest {` and `public void addition_isCorrect()`. This can be clicked on to either run all Unit Tests inside of class or run individual unit tests.
    * If you want to run all of the tests in the project you can right-click on the unit testing project in the Project Explorer and then select ![run-all-tests](https://user-images.githubusercontent.com/12504656/65444018-cfd34900-ddf4-11e9-9539-d96123848232.PNG) 
### Adding new tests
Adding tests for an existing method or class could not be easier. Simply move the cursor over the method/class that the unit test should be created for and then press **ctrl+shift+t**. An on-screen wizard will appear to help you create the necessary files for the unit test. Assertions are also easy to write because they all begin with `assertThat(something).` so once you type that Android Studio will give you autocomplete options from which you can choose to finish the statement. 
Test code should follow standard code style guidelines as outlined [in our wiki page](https://github.com/p2pchat/p2pChat/wiki/Setup-Android-Coding-Style).

### Continuous Integration
This project has been configured for Continuous Integration with [Circle-CI](https://circleci.com/). The project must be able to be compiled and all unit tests must pass before branches may be merged into master. 

![1](https://user-images.githubusercontent.com/12504656/66494318-12478780-ea7d-11e9-9e6d-873ebd4a26b5.PNG)

![2](https://user-images.githubusercontent.com/12504656/66494349-1ffd0d00-ea7d-11e9-8034-aa2548d84b8d.PNG)

![3](https://user-images.githubusercontent.com/12504656/66494361-268b8480-ea7d-11e9-920e-317a623f189a.PNG)

![4](https://user-images.githubusercontent.com/12504656/66494375-2be8cf00-ea7d-11e9-934a-2988145118cf.PNG)


## UI Testing
Testing functions individually with unit testing is not enough to ensure that functions work well together or that the project has been configured correctly. That is where UI testing comes in. We will be using [Espresso](https://developer.android.com/training/testing/espresso). Espresso simulates user input events such as tapping on buttons or swiping the screen. Code for UI tests can be found inside of the androidTest sub project. Below is an example Espresso UI test that checks if the text "Hello World!" is displayed on the screen. 

![UITestExample](https://user-images.githubusercontent.com/12504656/66328235-dcc26300-e8f1-11e9-8faf-001e784a78e2.PNG)

Here is minimal UI testing class:

![UITestFullExample](https://user-images.githubusercontent.com/12504656/66328486-58bcab00-e8f2-11e9-8184-7a410f1e606f.PNG)

Here are some of the important items from the above code:
  * All Espresso UI testing classes must start with the `@RunWith(AndroidJUnit4.class)`
  * Inside of the body of the UI testing class you must specify the class of the main activity. This is done with the snippet: `@Rule ActivityTestRule<MainActivity> activityRule = new ActivityTestRule<>(MainActivity.class);`
  * UI tests usually return void and are always attributed with `@Test`. 

### Project Configuration Files
App `build.gradle`:
```
apply plugin: 'com.android.application'

android {
    compileSdkVersion 29
    buildToolsVersion "29.0.2"
    defaultConfig {
        applicationId "com.example.p2pchat"
        minSdkVersion 19
        targetSdkVersion 29
        versionCode 1
        versionName "1.0"
        testInstrumentationRunner "androidx.test.runner.AndroidJUnitRunner"
    }
    buildTypes {
        release {
            minifyEnabled false
            proguardFiles getDefaultProguardFile('proguard-android-optimize.txt'), 'proguard-rules.pro'
        }
    }
}

dependencies {
    implementation fileTree(dir: 'libs', include: ['*.jar'])
    implementation 'androidx.appcompat:appcompat:1.1.0'
    implementation 'androidx.constraintlayout:constraintlayout:1.1.3'
    testImplementation 'com.google.truth:truth:1.0'
    androidTestImplementation 'androidx.test.ext:junit:1.1.1'
    androidTestImplementation 'androidx.test:runner:1.2.0'
    androidTestImplementation 'androidx.test.ext:truth:1.2.0'
    androidTestImplementation 'com.android.support.test:rules:1.0.2'
    androidTestImplementation 'androidx.test.espresso:espresso-core:3.2.0'
}
```

### Continuous Integration
Circle-CI is incapable of running Espresso UI tests so therefore UI tests must be run manually at the moment. Perhaps in the future we could configure Circle-CI with an external service such as [Firebase](https://firebase.google.com/) to automate UI testing. 

![espresso](https://user-images.githubusercontent.com/12504656/66329656-7c80f080-e8f4-11e9-9a94-ec1da733b78e.png)