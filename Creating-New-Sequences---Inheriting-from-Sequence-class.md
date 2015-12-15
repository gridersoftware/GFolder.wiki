To create a new basic sequence, you can inherit from the Sequence class.

```csharp
// Sequence class definition:
abstract class Sequence : ISequence<string>
```

With the Sequence class, the To, From, Minimum, and Maximum properties are all set as strings, and the Sequence class also provides a string array field named `range`, as well as a string array property named `Range`.