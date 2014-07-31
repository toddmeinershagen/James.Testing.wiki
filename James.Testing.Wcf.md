James.Testing.Rest is a dead simple library for calling soap-based services. It is designed to be simple enough for QA folks to leverage it in their own automation. In order to add it to your projects, you can use the following in the NuGet package manager console.

     >install-package James.Testing.Wcf

Below is a description of the supported features. There will be more coming in the near future!

Service Calls
-----------------

All service calls begin with the Service keyword and the type of service interface that is either provided by adding a WCF service reference or by referencing a shared contracts library.  It uses a fluent syntax going forward. No need for a novice coder to have to new() up any variables. All responses have a Result that is the type specified in the Call method and a Fault that is also related to the type specified in the Call.

**Example - Calling operation with successful result**

	Service<IPersonService>
                .Call(x => x.GetPerson(new GetPersonRequest {Id = _id}))
                .Verify(r => r.Result.Person.Id == _id)
                .Verify(r => r.Result.Person.FirstName == "Todd")
                .Verify(r => r.Result.Person.LastName == "Meinershagen")
                .Verify(r => r.Fault == null);

**Example - Calling operation with failure result**

	Service<IPersonService>
                .Call<GetPersonResult, FaultException<GeneralFault>>
                	(x => x.GetPerson(new GetPersonRequest {Id = _id}));
                .Verify(r => r.Result == null)
                .Verify(r => r.Fault.Detail.Message == "This is the message.")
                .Verify(r => r.Fault.Detail.StatusDescription == "PersonNotFound")
                .Verify(r => r.Fault.Detail.StatusCode == 404);