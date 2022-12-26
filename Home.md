This is a sample code targeted to using the TestContainers package for integration tests.

In this project, I created a sample API to save data in an SQL server by EF core7, third-party API, etc. Then I start to develop some tests for these APIs.

TestContainers package helps you to run your project and its dependencies with docker technology and request them independently or with a shared context.
I configure this project to run each test independently.

***

In the test project, there are four folders:
* Builders : 
* Fixtures
* Setup
* Meeting


## Builders folder
All the classes are responsible for creating data directly in the database and should locate there.


## Fixtures folder
In this folder, you could add fixture classes per technology or third-party services which using in your application.

Please inherit your fixture from BaseDatabaseFixture class. If you need to create a fixture for technologies - like EfContainerFixture class. But also if you are creating a fixture to use a third-party service you do not need the inheritance, like ThirdPArtyContainerFixture class. There are several fixtures in the folder and you can use them as a sample code.

## Setup folder
Understanding this folder is very important to learn about the code, thus please read this part more carefully.

Each API needs different dependencies, and loading all dependencies for each test could lead us to tolerate unnecessary costs, so we should load dependencies per test class to save resources. Thus I decided to create various fake API builders for different tests. 

In the first step, we should build a Fake API builder. This class is responsible to configure the application and dependencies that we wish to run for test -by using the fixture. All these builders should inherit the BaseFakeAp -like MinimalFakeApiBuilder or MaximalFakeApiBuilder. 

In the second step, we should add a type to the FakeApiType enum and use them in FakeApiFactory class. As you can see, the class is a simple factory to return chosen fake API; I have added two types per my two fake builders.

In continuation, you need to use the fake API builder in test classes.

## Meeting
To summarize, there are tests here. I have created test classes per API service, all of them are inherited from BaseIntegrationTest. There is an InitAsync that you can override in your test class to config much more things in your test. For example, in GetMeetingDetailsTests class I needed to config the application with the maximal API factory and also use MeetingBuilder for data preparation. thus I overrode the InitAsync and used it in that way.

