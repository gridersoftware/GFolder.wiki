The CharSequence class is used as a base class for classes that handle fixed ranges of characters. If your sequence specifically handles individual char values, you should derive from CharSequence.

```csharp
// Class definition:
abstract class CharSequence : Sequence
```

Your inherited class MUST meet the following requirements:
* You MUST inherit from ISequence.
* You MUST include a constructor that defines the minimum and maximum ranges of values, along with a unique header code.
* You SHOULD override ToString() and return the display name of your sequence. If you do not, the class name will be used.