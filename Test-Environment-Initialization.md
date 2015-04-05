# Overview
Quite often it happens that some of the tests share the same initialization routines. Most of the popular testing frameworks address this problem, but each in its own way. Sitecore.LiveTesting framework could have provided such common initialization routines for each of the popular frameworks, but since initialization is required in other scenarios apart from test execution, it was decided for Sitecore.LiveTesting to implement its own initialization workflow.  
In Sitecore.LiveTesting initialization is performed by means of so-called _initialization handlers_ and available only if the test class is derived from Sitecore.LiveTesting.Initialization.LiveTestWithInitialization. _Initialization handler_ is a type an instance of which will be created before certain action and will be disposed on action completion if _initialization handler_ implements System.IDisposable.  
Let's now consider different scenarios of how _initialization handlers_ can be used.

## Test Initialization
The most obvious scenario to apply _initialization handlers_ is test initialization and cleanup. Imagine that we have a web application and some part of its logic depends on the presence of environment variable and we would like to test what will happen if variable is available and what will be if not. Here is a short example of tests for these two scenarios:  

    using Sitecore.LiveTesting.Initialization;
    using NUnit.Framework;

    [TestFixture]
    public class SampleTestWithInitialization : LiveTestWithInitialization
    {
      private const string VariableName = "Variable";

      /* Without this initialization handler the following test would fail.
       * See constructor of the corresponding type for more details.     */
      [InitializationHandler(typeof(SampleInitializationHandler))]
      [Test]
      public void ShouldPerformActionBasedOnEnvironmentVariableValue()
      {
        this.MethodUnderTest();
      }

      /* This test would fail if initialization handler did not implement
       * System.IDisposable interface. See the implementation for more
       * details.                                                      */
      [Test]
      public void ShouldThrowExceptionIfEnvironmentVariableIsNotDefined()
      {
        Assert.Throws<System.InvalidOperationException>(this.MethodUnderTest);
      }

      private void MethodUnderTest()
      {
        string variable = System.Environment.GetEnvironmentVariable(VariableName);

        if (string.IsNullOrEmpty(variable)) 
        {
          throw new System.InvalidOperationException();
        }

        // Some application logic that depends on connection string data
      }

      private class SampleInitializationHandler : System.IDisposable
      {
        public SampleInitializationHandler() 
        {
          System.Environment.SetEnvironmentVariable(VariableName, "value");
        }

        public void Dispose()
        {
          System.Environment.SetEnvironmentVariable(VariableName, null);
        }
      }
    }  

Now when it is clear what _initialization handlers_ are designed for, let's consider the means by which they can be generalized in order to achieve their better reusability.  
One of the simpliest ways to make _initialization handler_ more generic is to introduce parameters. Here is how we could change the previous example (for brevity, only the changed methods are shown below):  

    [InitializationHandler(typeof(SampleInitializationHandler), VariableName)]
    [Test]
    public void ShouldPerformActionBasedOnEnvironmentVariableValue()
    {
      this.MethodUnderTest();
    }

    ...

    private class SampleInitializationHandler : System.IDisposable
    {
      private readonly string variableName;

      public SampleInitializationHandler(string variableName) 
      {
        this.variableName = variableName;
        System.Environment.SetEnvironmentVariable(this.variableName, "value");
      }

      public void Dispose()
      {
        System.Environment.SetEnvironmentVariable(this.variableName, null);
      }
    }  

If one would like to make _initialization handler_ extremely generic and receive a variable number of arguments, he can declare the constructor in following manner:  

    public SampleInitializationHandler(object[] arguments)  

or like  

    public SampleInitializationHandler(params object[] arguments)  