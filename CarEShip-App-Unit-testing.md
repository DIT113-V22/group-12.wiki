## Description
In this Milestone, we want to implement the android app testing for the UI and the methods. This will be done using Instrumental testing for the UI using Espresso and JUnit testing for the main important methods in the system. The  Unit testing will be implemented for both the Android app and Arduino parts of the product.  The testing will give the developer a way to quickly determine that each newly added app functionality works accordingly. The main objective for the testing is to ensure quality product delivery to the product owner and assert that the new system achieves the product goals and deliverables.

The android test is expected to do the following:
Test and verify that;
1. All the elements of a screen are being loaded and used.
2. All the intents take the user to the desired next screen.
3. All the OnClick functions and does their respective objectives.
4. All  the views used functions properly.
5. All the methods and behaviors like login and create account works as expected.

The Arduino test is expected to:
1. Test and verify that the MQTT connection is established successfully as expected.
Check and verify that the obstacle avoidance notification are published when expected
2. Test and verify that the autonomous driving feature runs as expected.
3. Test and verify that the basic car controls work successfully as expected.


## Functional requirements
1. The tests should give instant feedback if the tested screen or feature is functioning as expected.
2. The test should provide feedback in case any part of the code in the android or the Arduino code is not working properly as expected.
3. The test should be easy to modify.



## Non- functional requirements
1. The android test should successfully test and give feedback of any error 100% of the time.
2. The Arduino test should successfully test, verify and give feedback of any error in parts of the code 100% of the time.

## Example scenario
A staff member complains to the developer that the login screen crashes whenever trying to login and furthermore making issues in delivering the order to the customer. So the developer checks the unit tests regarding the login screens, and figures out that the unit test fails in a certain part, which gives the developers a better idea of what is wrong and how to fix it without making any further issues in the app and saving alot of time for both developers and staff. 