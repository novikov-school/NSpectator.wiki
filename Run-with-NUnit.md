We implement very simple method in our [samples](https://github.com/nspectator/NSpectator/tree/master/samples)

NUnit test fixture can call the inherited DebuggerShim (which is added while package install) which simply create context and run all the examples in all nested classes

It is a good starting point

```c#
using NSpectator;
using System;

namespace Bowling
{
    // create a class that inherit DebuggerShim to run all nested class specs
    [TestFixture]
    public class Score_calculation : DebuggerShim
    {
        [Test]
        public void Spectate() => DebugNestedTypes();

        class Describe_steps : Spec
        {
		    // implementation
		}
	}
}
```