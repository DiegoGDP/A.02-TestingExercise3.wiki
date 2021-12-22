Welcome to the A.02-TestingExercise3 wiki! In this wiki it will be explained how we did the testing phase for the exercise 3, whose code can be found either in the second theoretical exercise delivery or in this repository itself.

# Testing

For this purpose, it was necessary to develop some JUnit test cases, which can be found in this repository. We could classify them in two classes:
* Those on which we expect an exception to be thrown, in this case, an OutOfRangeException, created by us. First, we fill the necessary matrix for the program, and then we call the developed method with given values so that we know this exception will be thrown. If it happens, it is caught, the boolean value is now true, and the assert call makes the test pass.<br/>
![RangeTest](https://user-images.githubusercontent.com/91602510/147012865-b576560c-ae73-45a3-b9b0-33a169ab8728.png)
* Those on which we expect a certificate level value to be returned. The process is quite similar, but now we use values knowing that a given certificate level is going to be returned. If so, we compare it with the expected output and if it is true, the assert call makes the test pass.<br/>
![IntervalTest](https://user-images.githubusercontent.com/91602510/147012884-8d09f9a5-b902-4160-bb96-380df28eb2ba.png)


# Report