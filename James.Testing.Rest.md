James.Testing.Rest is a dead simple library for calling rest-based services.  It is designed to be simple enough for QA folks to leverage it in their own automation.

	>install-package James.Testing.Rest

Below is a description of the supported features.  

Requests
-----------------
All requests begin with the Request keyword and use a fluent syntax going forward.  No need for a novice coder to have to new() up any variables.  All responses have a StatusCode, Body, and Headers.

### Verifying a GET Request
Most of the time, QA people will be calling your API and wanting to get back some information to verify.  The Get() method provides an interface for specifying the uri and return type so that the coder can Verify() things in a strongly-typed setting.  All responses have 

**Example:**

	Request
		.Get<IEnumerable<Person>>("http://somehost.com/People")
		.Verify(r => r.Body.Count == 2)
		.Verify(r => r.StatusCode == HttpStatusCode.OK);



### Executing an Action with a Timeout Period

In other cases, you might want to execute a given action for a given time period.  For instance, if you have a requirement to expect a response within 30 seconds, you can set the maximum timeout period to 30 seconds for your assertions.  This method also allows a user to set a given wait time between executions of a given action.

**Example:**

	var counter = 0;
	Action action = () => counter++;
	action.ExecuteWithTimeout(timeoutInSeconds, waitTimeInSeconds);

### Executing an Action while Gulping Exceptions

Sometimes when you execute an action you expect an exception to occur, but you don't want the exception to cause a failure because there is something else you need to verify.  This method will do just the trick.

**Example:**

	var counter = 0;
	Action retryAction = () =>
		{
			while (counter++ < 3)
			{}
		};

	action.GulpException();
	counter.Should().Be(3);
