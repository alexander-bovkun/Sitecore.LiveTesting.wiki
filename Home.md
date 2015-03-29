# Overview
Sitecore.LiveTesting framework serves for the purpose of test execution in real ASP .NET environment. Here is a simple NUnit test that demostrates one of the problems that usually arise when executing tests that rely on ASP .NET and Sitecore functionality (for certainty, lets assume that the test assembly is located beneath \bin catalog of ASP .NET Web Application):  
    
    using NUnit.Framework;

    [TestFixture]
    public class SampleTest
    {
      [Test]
      public void ShouldGetSitecoreConfiguration()
      {
        System.Web.Configuration.WebConfigurationManager.OpenWebConfiguration("/");
      }
    }  

When the test is run it turns out that ASP .NET infrastructure has not been initialized yet and the test crashes. If it is highly desirable to test interaction between your code and ASP .NET, Sitecore.LiveTesting will come to rescue! All you need to do is derive from Sitecore.LiveTesting.LiveTest class:  
    
    using NUnit.Framework;

    [TestFixture]
    public class SampleTest : Sitecore.LiveTesting.LiveTest 
    {
      [Test]
      public void ShouldGetSitecoreConfiguration()
      {
        System.Web.Configuration.WebConfigurationManager.OpenWebConfiguration("/");
      }
    }  

For the example above it is assumed that the test assembly is located in the \bin catalog of the web application. If that is not the case, you can simply add the following setting with the path to the physical location of your web application into the App.config file of your test project:  
    
    <add key="Sitecore.LiveTest.WebsitePath" value="PathToWebApplication" />  

If this setting is not specified, it will be assumed that the test assembly resides in \bin catalog of the web site as we have seen before.