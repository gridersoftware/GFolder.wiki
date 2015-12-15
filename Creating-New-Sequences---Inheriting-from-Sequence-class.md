To create a new basic sequence, you can inherit from the Sequence class.

```csharp
// Sequence class definition:
abstract class Sequence : ISequence<string>
```

With the Sequence class, the To, From, Minimum, and Maximum properties are all set as strings, and the Sequence class also provides a string array field named `range`, as well as a string array property named `Range`.

A class inheriting from Sequence class must meet the following requirements:
* You MUST also inherit ISequence
* You MUST have at least one constructor that takes from and to as parameters.
* You SHOULD override ToString() and return the display name of your sequence. If you do not, the class name will be used.
* You MUST override SetRange().
* You MUST override GenerateSequence().
* If using external information to generate your range AFTER the base constructor runs, you MUST check for `range == null` at the start of GenerateSequence(). 
* You MUST override GenerateCode().
* You MUST hide/override TrySetFrom(string).
* You MUST hide/override TrySetTo(string).
* You MUST hide/override NewSequence().