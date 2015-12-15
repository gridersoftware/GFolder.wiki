To create a new basic sequence, you can inherit from the Sequence class.

```csharp
// Sequence class definition:
abstract class Sequence : ISequence<string>
```

With the Sequence class, all of the Range and Output elements of the Sequence class are strings, as well as the From and To properties.
