# [THIS PULL REQUEST NEEDS TO BE MERGED BEFORE THIS ARTICLE IS VALID](https://github.com/NickyWeber/SpriteBuilder/tree/feature/%23501_4_migration)


# Getting started with (Unit) Testing in SpriteBuilder


## Creating Tests

You can and should put test cases in the `SpriteBuilder Tests` folder. 

![image](https://raw.githubusercontent.com/spritebuilder/SpriteBuilder/develop/Documentation/DeveloperWiki/getting_started_tests/spritebuilder_project.png)

Try to use the same group structure as in the SpriteBuilder folder, see screenshots.

_Folder structure of code to be tested_
 
![image](https://raw.githubusercontent.com/spritebuilder/SpriteBuilder/develop/Documentation/DeveloperWiki/getting_started_tests/spritebuilder_project_structure.png)

_Folder structure for tests_

![image](https://raw.githubusercontent.com/spritebuilder/SpriteBuilder/develop/Documentation/DeveloperWiki/getting_started_tests/tests_folder_structure.png)

<br /> 

Tests in SpriteBuilder use the XCTest framework. You can easily create new test cases by using the XCode template.

![image](https://raw.githubusercontent.com/spritebuilder/SpriteBuilder/develop/Documentation/DeveloperWiki/getting_started_tests/xcode_xctest_template.png)

Give the test a name following the pattern: `<ClassName>_Tests`

Like in the example above, the class `MoveFileCommand` would get a test called `MoveFileCommand_Tests`.

__Make sure the test case is in the `SpriteBuilder Tests` target only__

## Basics 

You can run tests in XCode hitting __⌘U__ or using the toolbar button, just click hold and it'll show a dropdown, choose Test.

Every test case is a single file class inheriting from `XCTestCase`. To add tests, just add methods prefixed with `test`, like `testAwesomeFireworksIlluminatingTheNightSky`. Try to give the test a name that describes what it is doing. XCode will run all methods starting with `test`.

There are two methods of importance, this code is generated for you by the template:

```
- (void)setUp
{
    [super setUp];
    // Put setup code here. This method is called before the invocation of each test method in the class.
}

- (void)tearDown
{
    // Put teardown code here. This method is called after the invocation of each test method in the class.
    [super tearDown];
}
```

If you don't have `setUp` or `tearDown` code you can remove the methods.

Every test method should contain at least one XCTAssertABC statement, otherwise it'll just pass. [Some documentation on the assert macros](http://appleprogramming.com/blog/2013/12/26/xctest-assertions-documentation/). Please make use of the `format...` (Like `NSLog()`) parameter to add more helpful information about a failing test. A failing tests means reading code and possibly debugging, every piece of information can help to figure out why a test failed. 

XCode provides a neat [Test Navigator](https://developer.apple.com/library/ios/recipes/xcode_help-test_navigator/Recipe.html#//apple_ref/doc/uid/TP40013329-CH1-SW1). 

![image](https://raw.githubusercontent.com/spritebuilder/SpriteBuilder/develop/Documentation/DeveloperWiki/getting_started_tests/xcode_test_navigator.png)

That's it, you're good to go. There are a few more helpful note below, especially for AppCode users.

How to write tests is beyond this article but there is hope:

__Books:__

* [Test-driven Development: By Example](http://books.google.de/books?id=CUlsAQAAQBAJ&printsec=frontcover#v=onepage&q&f=false)
* [Clean Code: A Handbook of Agile Software Craftsmanship - Chapter 9](http://books.google.de/books?id=_i6bDeoCQzsC&printsec=frontcover#v=onepage&q&f=false)
* [Working Effectively with Legacy Code](http://books.google.de/books?id=fB6s_Z6g0gIC&printsec=frontcover&dq=Working+Effectively+with+Legacy+Code&hl=en&sa=X&ei=t5rDU4D0IMv-ygOhrIHYDQ&ved=0CCEQ6AEwAA#v=onepage&q=Working%20Effectively%20with%20Legacy%20Code&f=false)

__Web:__

* [Unit Testing Tutorial for iOS: Xcode 4 Quick Start Guide - raywenderlich.com](http://www.raywenderlich.com/3716/unit-testing-tutorial-for-ios-xcode-4-quick-start-guide)
* [Unit Tests - MartinFowler.com](http://martinfowler.com/bliki/UnitTest.html)
* Suggestions please


## Misc

### Helpers

In the folder `TestHelpers` you can find some useful stuff.

* `SBAsserts.h` hosts `SBAssertStringsEqual` to easily compare strings and prints some info on the console
* `ObserverTestHelper` is meant to reduce boilerplate code for testing notification with OCMock
* `FileSystemTestCase` extends XCTestCase to provide an environment for writing tests that involves the file system 

### Resource Files

More advanced tests can benefit from pre-generated files, e.g. a sound file. To make use of those files you can add them to the `Resources` group, make sure those are in the copy bundle resources phase of the `SpriteBuilder Test` target. The test can then take a hold on those files with Apple's `NSBundle` class.


### Mocks 
For the mockists among us we added the [OCMock framework](http://ocmock.org/).


### Excluding Code from Tests
If you got code that should not be tested within a class, like an alert being shown, exclude the code by wrapping it in a 

```
#ifndef TESTING
// Some code not to be compiled for test target
#endif

```

### Preprocessor Macros

If there is need for more preprocessor macros defined at a target level, add those to the `SpriteBuilder` target, __not__ the `SpriteBuilder Tests` target. There is a special Build Configuration `Testing` for this purpose.

![image](https://raw.githubusercontent.com/spritebuilder/SpriteBuilder/develop/Documentation/DeveloperWiki/getting_started_tests/testing_build_config.png)

### AppCode

__AppCode users__ need to add a _Run Configuration_ to run tests. Main Menu -> Run -> Edit Configurations. Hit the + button and select XCTest/Kiwi, give it a name. Select Target and Configuration like in the screenshot. Unlike XCode (⌘U) you have to select a configuration first to run tests. 

![image](https://raw.githubusercontent.com/spritebuilder/SpriteBuilder/develop/Documentation/DeveloperWiki/getting_started_tests/appcode_run_configuration.png)







