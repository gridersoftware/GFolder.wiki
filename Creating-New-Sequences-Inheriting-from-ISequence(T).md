More complex sequences can be created using ISequence<T>.

```csharp
// Interface definition:
interface ISequence<T> : ISequence
```

When inheriting from ISequence<T>, you must meet these requirements:
* You SHOULD include a constructor that takes `from` and `to` as parameters.
* You MUST implement the properties:
    * Output
    * Minimum
    * Maximum
    * From
    * To
    * Code
    * Header
* You MUST include a call to GenerateSequence() in set_From and set_To.
* You MUST implement methods:
    * GenerateSequence()
    * SetRange()
    * GenerateCode()
* You MUST explicitly implement properties:
    * ISequence.Minimum
    * ISequence.Maximum
    * ISequence.From
    * ISequence.To
* You SHOULD override ToString() and return the display name of your sequence. If you do not, the fully-qualified class name will be used.
