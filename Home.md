Welcome to the A.02-TestingExercise3 wiki! Developed by Ángel Domenech Sánchez and Diego Guerrero del Pozo. In this wiki it will be explained how we did the testing phase for the exercise 3, whose code can be found either in the second theoretical exercise delivery or in this repository itself.

# Testing

For this purpose, it was necessary to develop some JUnit test cases, which can be found in this repository. We could classify them in two classes:
* Those on which we expect an exception to be thrown, in this case, an OutOfRangeException, created by us. First, we fill the necessary matrix for the program, and then we call the developed method with given values so that we know this exception will be thrown. If it happens, it is caught, the boolean value is now true, and the assert call makes the test pass.<br/><br/>
![RangeTest](https://user-images.githubusercontent.com/91602510/147012865-b576560c-ae73-45a3-b9b0-33a169ab8728.png)
* Those on which we expect a certificate level value to be returned. The process is quite similar, but now we use values knowing that a given certificate level is going to be returned. If so, we compare it with the expected output and if it is true, the assert call makes the test pass.<br/><br/>
![IntervalTest](https://user-images.githubusercontent.com/91602510/147012884-8d09f9a5-b902-4160-bb96-380df28eb2ba.png)

Overall, we have two tests of the first type, and seven of the second (One per each interval and one extra for the boundary value 100). The test only needs to be executed so we can see the results in the following section.


# Report

Thanks to the Jacoco and Surefire plugins, reports are automatically generated, so we can know what happened during the tests. First, we get a .txt file, whose content is as it follows:<br/>
-------------------------------------------------------------------------------<br/>
Test set: test.Test<br/>
-------------------------------------------------------------------------------<br/>
Tests run: 9, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.37 sec<br/><br/>

We can observ how the nine aforemenetioned test are executed, and all of them passed. Also we can see how much time it took overall. But we also get a .xml file, whose content is the following:<br/><br/>
![XMLReport](https://user-images.githubusercontent.com/91602510/147013570-03d077b2-cf3d-4856-b3f6-c45b5375e692.png)