James.Testing.Pdf is a library for interacting with .pdf documents/content. It is designed to be simple enough for QA folks to leverage it in their own automation but powerful enough to be leveraged in multi-threaded scenarios such as performance testing. 

In order to add it to your projects, you can use the following in the NuGet package manager console.

     >install-package James.Testing.Pdf

Source can be found [here](https://github.com/toddmeinershagen/James.Testing).  Below is a description of the supported features. There will be more coming in the future!

Loading Content
-----------------

All loading of content begins with the Content keyword.  It uses a fluent syntax going forward. No need for a novice coder to have to new() up any variables.  You can load content by either passing in a file path, byte array, or stream.

**Example:  Loading Content - File Path**

	Content
		.From("c:\sample.pdf"))
		.Verify(d => d.IsPdf() == true);

**Example:  Loading Content - Byte Array**

	Content
		.From(File.ReadAllBytes("c:\sample.pdf")))
		.Verify(d => d.IsPdf() == true);

**Example:  Loading Content - File Stream**

	using (var stream = new FileStream("c:\sample.pdf"))
	{
		Content
			.From(stream)
			.Verify(d => d.IsPdf() == true);
	}

Verifying Content
-----------------

Once content has been loaded, you can verify things about that content.

**Example:  Verify that document is a .pdf**

	Content
		.From("c:\sample.pdf")
		.Verify(d => d.IsPdf() == true);

Notice that the Verify() method from the James.Testing library is being used to check the IsPdf() method of the content that is returned after loading.  You can also check for the version of the .pdf document.

**Example:  Verify that document is a .pdf with version**

	Content
		.From("c:\sample.pdf")
		.Verify(d => d.IsPdf(1.0) == true);

You can also check for the number of pages contained within the document.

**Example:  Verify that document has a number of pages**

	Content
		.From("c:\sample.pdf")
		.Verify(d => d.Has(2).Pages == true);

You can also check to see if various bits of content are contained within a certain page.  This content can currently be string or number-based.

**Example:  Verify that page has certain content**

	Content
		.From("c:\sample.pdf")
		.Verify(d => d.Page(1).Contains("Net Charges"))
		.Verify(d => d.Page(1).Contains(1.25));

In addition, you can get access to the Text() of a given page within the document, and ask any questions that you could ask of a string.

**Example:  Verifying that a page's text has certain attributes**

	Content
		.From("c:\sample.pdf")
		.Verify(d => d.Page(1).Text().StartsWith("Net Charges"));

Thread-Level Context for Content
--------------------------------

Once you have loaded content, you can refer to that content in other methods by calling the Current() property.  

**Example:  Recovering content in second method**

	[SetUp]
	public void given_existing_file()
	{
		Content
			.From("c:\sample.pdf");
	}

	[Test]
	public void when_checking_for_pdf_should_be_true()
	{
		Content
			.Current()
			.Verify(d => d.IsPdf() == true);
	}

	[Test]
	public void when_checking_has_3_pages_should_be_true()
	{
		Content
			.Current()
			.Verify(d => d.Has(3).Pages() == true);
	}

**Example:  Multi-threaded calling**

	Action action1 = () =>
	{
		Content
			.From("c:\sample1.pdf");

		Content
			.Current()
			.Verify(d => d.IsPdf() == true);
	}

	Action action2 = () =>
	{
		Content
			.From("c:\sample2.pdf");

		Content
			.Current()
			.Verify(d => d.IsPdf() == true);
	}

	Parallel.Invoke(action1, action2);

In the example above, two actions are prepared loading different files.  Both actions are executed simultaneously within different threads and can maintain different content.  This is particularly useful in performance or load testing cases.