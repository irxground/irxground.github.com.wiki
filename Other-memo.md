# Memo

# Almost unique id

Java

```Java
class System {
    public static int identityHashCode(Object x);
}
```

C#: ``Object.GetHashCode()`` のoverrideしてないものを呼ぶらしい

```CSharp
using System.Runtime.CompilerServices;
class RuntimeHelpers {
    public static int GetHashCode(Object o);
}
```