# Check in tests
 While developing the SDK the intent was to mirror any changes to product code with unit tests in the "CheckinTests" folder. Whenever product code is changed or new code is added we should have tests here to represent the changes.
It's pretty convenient to run checkin tests from Visual Studio with Chutzpah:

![](https://cloud.githubusercontent.com/assets/10049593/9046842/76e0ba72-39e2-11e5-8a26-25dbd878b395.png)

# End to end tests 
 These tests target scenarios which are difficult to unit test including:
	i. Verify back-compat scenarios with old versions of the snippet
	ii. Verify that data collection responds with HTTP 200 OK
	iii. Verify auto-collection of exceptions
	iv. Verify that all public API usage works

For those we've got a qunit harness (one per each test as they interfere with each other). Couldn't set up Chutzpah for them correctly, however "View in Browser" does the trick.

![](https://cloud.githubusercontent.com/assets/10049593/9046844/7b11d4d2-39e2-11e5-8ce8-c407307d33fd.png)