All unit tests can be found in the test-src folder in the eclipse project.

## Mocked Unit Tests

The following unit tests can be run from within the eclipse environment with no preparation:

* DotbarItemFactoryTest
* DotbarPresentationImplTest
* RotatedTextItemFactoryTest
* RotatedTextPresentationImplTest

These tests use Mockito to simulate the BIRT runtime environment. To run these you'll need to add the following jars to the project build path. They can be obtained from search.maven.org.

* byte-buddy-0.6.14.jar
* hamcrest-core-1.3.jar
* junit-4.12.jar
* mockito-core-2.0.31-beta.jar
* objenesis-2.2.jar

To run one of these tests from within the eclipse environment, right-click on the java file, choose run-as and then junit test.

## Report Engine Unit Tests

EventHandlerTest cannot use Mockito so instead it starts up a BIRT engine, runs a test report, and then checks the output.  In order for this to work you will need to give it the proper classpath.  Set up a run configuration as follows:

1. Export birt.controls.lib as a deployable plug-in to a directory of your choice.
1. In Run or Debug configurations, add a new JUnit test and make the test class innovent.birt.controls.test.EventHandlerTest.  
2. In the classpath tab click on User Entries and Add External JAR.
1. Add the plug-in jar you created in step 1.
1. From the 4.5.0 BIRT runtime library, add the following:
 * org.eclipse.birt.runtime_4.5.0.jar, 
 * org.w3c.css.sac_1.3.1.v200903091627.jar, and 
 * all org.apache.batik.*.jar.
1. Add the following (which can be obtained from search.maven.org):
 * byte-buddy-0.6.14.jar
 * hamcrest-core-1.3.jar
 * junit-4.12.jar
 * mockito-core-2.0.31-beta.jar
 * objenesis-2.2.jar
1. Click run or debug.