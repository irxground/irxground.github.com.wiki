## コーディング規約



## 宣言の順番
クラス宣言が長い場合（フィーリングでは画面の高さを超える場合）
`// ----- -----` といった水平線で区切る

```CSharp
public class Foo {
  // ----- ----- ----- ----- fields ----- ----- ----- -----
  // まず定数
  private const string TOKEN = "aaporiutaio";
  
  // 次に static 変数
  private static some = 3
  // 次が普通の変数、最初はアンダースコアから始める
  private int _fieldA;

  // ----- ----- ----- ----- property ----- ----- ----- -----
  // 自動実装のプロパティが先で、手動の実装が後、手動でも簡単なものを上に
  public string FieldB { get; set; }
  public string FieldC { get; private set; }
  public int FieldA { get { return _fieldA; } }

  public int DoubleB {
     get { return FieldB + FieldB; }
     set { FieldB = value.SubString(0, value.Length / 2; }
  }

  // ----- ----- ----- ----- property ----- ----- ----- -----

  // 先に static メソッドの public -> private の順で
  // 次にインスタンスメソッドの public -> protected -> private 。

  public static void GetHoge() { ... }
  private static void SearchHoge() { ... }
  public bool DoFoo() { /* use DoFooCore() */ }
  proteced virtual bool DoFooCore() { ... }
  private virtual void CheckFooCondition() { if (!isFoo) throw ... }
}
```


