[![James.Testing.Pdf](https://badge.fury.io/nu/james.testing.Pdf.svg)](https://badge.fury.io/nu/james.testing.Pdf)

James.Testing.Pdf is a library for interacting with .pdf documents/content. It is designed to be simple enough for QA folks to leverage it in their own automation but powerful enough to be leveraged in multi-threaded scenarios such as performance testing. 

In order to add it to your projects, you can use the following in the NuGet package manager console.

```
>install-package James.Testing.Pdf
```
Source can be found [here](https://github.com/toddmeinershagen/James.Testing).  The library supports the following features.  Click on each link for a description of the supported features. There will be more coming in the future!

* [Loading Content](https://github.com/toddmeinershagen/James.Testing/wiki/James.Testing.Pdf#loading-content)
* [Verifying Content](https://github.com/toddmeinershagen/James.Testing/wiki/James.Testing.Pdf#verifying-content)
* [Thread-Level Content for Content](https://github.com/toddmeinershagen/James.Testing/wiki/James.Testing.Pdf#thread-level-context-for-content)

**Note** - As of 1.0.3 release, the library depends on [Spire.Pdf](http://www.e-iceblue.com/Introduce/free-pdf-component.html) instead of [iTextSharp](http://itextpdf.com/).  This is due to licensing restrictions related to the old product.  [Spire.Pdf](http://www.e-iceblue.com/Introduce/free-pdf-component.html) is a commercial library, but this free version allows working with documents up to 10 pages.  If you need to work with documents that are larger, please add an issue so that we can release a separate version for [iTextSharp](http://itextpdf.com/).

Loading Content
-----------------

All loading of content begins with the Content keyword.  It uses a fluent syntax going forward. No need for a novice coder to have to new() up any variables.  You can load content by either passing in a file path, byte array, or stream.

**Loading Content from File Path**
```csharp
Content
	.From("c:\sample.pdf"))
	.Verify(d => d.IsPdf() == true);
```
**Loading Content from Byte Array**
```csharp
Content
	.From(File.ReadAllBytes("c:\sample.pdf")))
	.Verify(d => d.IsPdf() == true);
```
**Loading Content from File Stream**
```csharp
using (var stream = new FileStream("c:\sample.pdf"))
{
	Content
		.From(stream)
		.Verify(d => d.IsPdf() == true);
}
```
Verifying Content
-----------------

Once content has been loaded, you can verify things about that content.

**Verifying Document is a PDF**
```csharp
Content
	.From("c:\sample.pdf")
	.Verify(d => d.IsPdf() == true);
```
Notice that the Verify() method from the James.Testing library is being used to check the IsPdf() method of the content that is returned after loading.  You don't have to use the Verify() method.  If you want to use another library such as [Fluent Assertions](https://www.nuget.org/packages/FluentAssertions/), you could write the same thing as follows:

```csharp
var content = Content
	.From("c:\sample.pdf")
	.VerifyThat(d => d.IsPdf().Should().BeTrue());
```
For all of the verifications below, you can use the same technique.  There is nothing in the James.Testing.Pdf library that forces assertions via the Verify() method.

**Verifying Document is a PDF with Version**

You can also check for the version of the .pdf document.
```csharp
Content
	.From("c:\sample.pdf")
	.Verify(d => d.IsPdf(1.0) == true);
```
**Verifying Document Has Number of Pages**

You can also check for the number of pages contained within the document.
```csharp
Content
	.From("c:\sample.pdf")
	.Verify(d => d.Has(2).Pages == true);
```
**Verifying Page Contains Content**

You can also check to see if content is contained within a certain page.  This content can currently be string or number-based.
```csharp
Content
	.From("c:\sample.pdf")
	.Verify(d => d.Page(1).Contains("Net Charges"))
	.Verify(d => d.Page(1).Contains(1.25));
```
**Veryifying a Page's Text Property**

In addition, you can get access to the Text() of a given page within the document and ask any questions that you could ask of a string.
```csharp
Content
	.From("c:\sample.pdf")
	.Verify(d => d.Page(1).Text().StartsWith("Net Charges"));
```
Thread-Level Context for Content
--------------------------------

Once you have loaded content, you can refer to that content in other methods by calling the Current() property.  

**Accessing Content in Multiple Methods**
```csharp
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
```
**Accessing Content from Multiple Threads**

The James.Testing.Pdf library is thread-safe.  In the example below, two actions are prepared loading different files.  Both actions are executed simultaneously within different threads and can maintain different content.  This is particularly useful in performance or load testing scenarios.
```csharp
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
```