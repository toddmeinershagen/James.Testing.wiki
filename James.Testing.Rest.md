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

### Verifying a POST Request

### Verifying a DELETE Request

### Verifying a PUT Request
