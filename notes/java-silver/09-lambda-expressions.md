# 📘 Java Silver 対策講座 / 9. ラムダ式 勉強ノート

> [📄 完全テキスト](../../text/java-silver/09-lambda-expressions.md) ｜ [📝 確認問題](../../quiz/java-silver-quiz.md) ｜ [第9回まとめ](../by-lesson/lesson-09.md)

## ✅ 学習成果チェックリスト（シラバス）

- [ ] 例外処理の必要性を理解し、記述方法を把握していること。
- [ ] 匿名クラスの記法からラムダ式の記法に変換できること。

## 📌 単元要約

Java 8で導入されたラムダ式を理解するための前提知識として、ネストクラス（非static/static）、ローカルクラス、匿名クラス、関数型インタフェース（Predicate/Consumer/Supplier等）を順に学ぶ単元です。さらに、ラムダ式の基本構文とJava Silver試験で頻出の省略記法ルール（型名省略・()省略・{}とreturnの同時省略）を正確に押さえます。

## 📝 要点サマリー

- ネストクラスは外部クラスのprivateメンバにもアクセス可能。非staticは `mt.new MyInner()`、staticは `new MyTopLevelS.StaticNested()` でインスタンス化する
- ローカルクラスはメソッド内でのみ有効で、アクセス修飾子やstaticは付与不可。メソッド内のローカル変数・引数はfinalまたは事実上final（JDK 8以降）のみアクセス可能
- 匿名クラスは名前を持たないネストクラスで、`new クラス名/インタフェース名() { ... }` の形で定義と同時にインスタンス化する
- 関数型インタフェースは抽象メソッドが1つだけのインタフェース（default/staticメソッドやObjectクラスのpublicメソッドは含まれてよい）
- java.util.functionの代表例：Predicate<T>（boolean test(T t)）、Consumer<T>（引数を受け取り戻り値なし）、Supplier<T>（結果を供給）
- ラムダ式の型名省略：省略する場合はすべての引数の型名を省略する必要がある（一部だけ省略はエラー）
- ラムダ式の{}とreturn：処理がreturn文1行のみのとき{}とreturnを両方同時に省略できる（片方だけの省略はエラー）
- ラムダ式の()省略：引数が1つだけのとき()を省略できるが、その場合は型名も必ず省略する（引数0個・2個以上は()必須）

## 💻 重要コマンド・コード例

**ページ3（第8章 ラムダ式 - ネストクラスの定義と特徴）**

```
class <外部クラス名> {
  // 外部クラスの変数とメソッド
  ...
  class <ネストクラス名> {
    // ネストクラスの変数とメソッド
    ...
  }
}
```

**ページ4（第8章 ラムダ式 - 非staticなネストクラスの使用例 (Sample8_1.java 前半)）**

```
public class Sample8_1 {
  public static void main(String[] args) {
    String ext = "From external class";
    // 外部クラスのインスタンス化
    MyTopLevel mt = new MyTopLevel();
    // 外部クラスのメソッド呼び出し
    mt.createNested();
    // 外部クラスが持つネストクラスのインスタンス化
    MyTopLevel.MyInner inner = mt.new MyInner();
    // ネストクラスのメソッド呼び出し
    inner.accessInner(ext);
  }
}
class MyTopLevel { // 外部クラス
  private String top = "From Top level class";
  MyInner minn = new MyInner();
  public void createNested() {
    // ネストクラスのメソッド呼び出し
    minn.accessInner(top);
  }
```

**ページ5（第8章 ラムダ式 - 非staticなネストクラスの使用例 実行結果 (Sample8_1.java 後半)）**

```
// ネストクラスの定義
  class MyInner {
    public void accessInner(String st) {
      System.out.println(st);
    }
  }
}
```

**ページ6（第8章 ラムダ式 - staticなネストクラスの使用例 (Sample8_2.java)）**

```
public class Sample8_2 {
  public static void main(String[] args) {
    String ext = "From external class";
    MyTopLevelS.gateToStatic();
    MyTopLevelS.StaticNested sn =
        new MyTopLevelS.StaticNested();
    sn.accessStaticNested(ext);
  }
}
class MyTopLevelS {
  private static String top = "From top level class";
  public static void gateToStatic() {
    StaticNested s = new StaticNested();
    s.accessStaticNested(top);
  }
  // staticなネストクラスの定義
  static class StaticNested {
    public void accessStaticNested(String st) {
      System.out.println(st);
    }
  }
}
```

**ページ7（第8章 ラムダ式 - ローカルクラス）**

```
class <外部クラス名> {
  void funcX(...) {
    class <ネストクラス名> {
      void funcX(...) { ... }
    }
  }
}
```

**ページ8（第8章 ラムダ式 - ローカルクラスの使用例 (Sample8_3.java 前半)）**

```
public class Sample8_3 {
  public static void main(String[] args) {
    LocalOuter outer = new LocalOuter();
    outer.method("param1", "param2");
  }
}
class LocalOuter {
  private String outerVal = "outerVal";
  public void method(final String param1, String param2) {
    final int x = 10;
    int y = 20;
    // ローカルクラスの定義
    class LocalInner {
      void method() {
        System.out.println("outerVal : " + outerVal);
        System.out.println("x        : " + x);
        System.out.println("y        : " + y);
        System.out.println("param1   : " + param1);
        System.out.println("param2   : " + param2);
```

**ページ9（第8章 ラムダ式 - ローカルクラスの使用例 実行結果 (Sample8_3.java 後半)）**

```
}
    }
    LocalInner inner = new LocalInner();
    inner.method();
    outerVal = "hello"; // LocalOuterクラスのインスタンス変数は変更してもエラーが出ない
    // y = 10; // ここのコメントを外すと18行目でコンパイルエラー
    // param2 = "hello"; // ここのコメントを外すと21行目でコンパイルエラー
  }
}
```

**ページ10（第8章 ラムダ式 - 匿名クラス (Sample8_4.java 1/3)）**

```
public class Sample8_4 {
  public static void main(String[] args) {
    // 外部クラスのオブジェクト生成
    AnonymityOuter outer = new AnonymityOuter();
    // 外部クラスメソッドから匿名クラスのオブジェクト生成
    System.out.println("Create the Inner class object.");
    outer.makeTheInner();
  }
}
class AnonymitySuper {
```

**ページ11（第8章 ラムダ式 - 匿名クラスの使用例 (Sample8_4.java 2/3)）**

```
private int i = 0;
  public void display() {
    System.out.println("This is MySuper Class.");
    System.out.println("i = " + i);
  }
}
// 外部クラス
class AnonymityOuter {
  private int size = 5;
  public void makeTheInner() {
    // ローカル変数
    String str = "local variable";
    final String finalStr = "final variable.";
    // AnonymitySuperをスーパークラスとした匿名クラスを定義
    (new AnonymitySuper() {
      // 匿名クラスのメソッド定義（オーバーライド）
      public void display() {
```

**ページ12（第8章 ラムダ式 - 匿名クラスの使用例 実行結果 (Sample8_4.java 3/3)）**

```
System.out.println("This is Anonymous Class.");
        System.out.println("finalStr : " + finalStr);
        System.out.println("size     : " + size);
        // 以下はfinal指定ではないが、変数strの値が変更されていないため実行可能(JDK 8)
        System.out.println("str : " + str);
      }
    }).display(); // 匿名クラス内のメソッド呼び出し
  }
}
```

**ページ14（第8章 ラムダ式 - ラムダ式とPredicateインタフェース）**

```
public interface Predicate<T> {
  boolean test(T t);
  // (省略)
}
```

**ページ15（第8章 ラムダ式 - ラムダ式の基本構文と使用例 (Sample8_5.java)）**

```
import java.util.function.*;
public class Sample8_5 {
  public static void main(String[] args) {
    Predicate<String> pre = (String t) -> {
      return t.equals("Hello");
    };
    System.out.println(pre.test("Hello"));
    System.out.println(pre.test("1"));
  }
}
```

**ページ16（第8章 ラムダ式 - ラムダ式の省略記法①（引数の型名省略））**

```
// aの型名は省略せず、bの型名のみ省略しているのでエラー
// (int a, b) -> {
//   処理内容
// }
```

**ページ17（第8章 ラムダ式 - ラムダ式の省略記法②（{}とreturnの同時省略））**

```
// 省略OK:
// (抽象メソッドの引数名) -> 戻り値;
// エラー例1（{}があるのにreturnが無い）:
// (抽象メソッドの引数名) -> { 戻り値; }
// エラー例2（{}が無いのにreturnがある）:
// (抽象メソッドの引数名) -> return 戻り値;
```

**ページ18（第8章 ラムダ式 - ラムダ式の省略記法③（void・1行処理・引数の()省略））**

```
// 引数が1つだけのとき()省略OK（型名も必ず省略）:
// 抽象メソッドの引数名 -> { 処理内容; }
// エラー例:
// a, b -> { 処理内容 }
// int a -> { 処理内容 }
```

**ページ19（第8章 ラムダ式 - ラムダ式の省略記法まとめと使用例 (Sample8_6.java)）**

```
import java.util.function.*;
public class Sample8_6 {
  public static void main(String[] args) {
    // Predicate<String> pre = (String t) -> { return t.equals("Hello"); };
    Predicate<String> pre = t -> t.equals("Hello");
    System.out.println(pre.test("Hello"));
    System.out.println(pre.test("1"));
  }
}
```

## 📖 重要用語の解説

| 用語 | 意味・解説 |
|---|---|
| ネストクラス | トップレベルクラスの内部に定義されたクラス。外部クラスのprivateメンバにもアクセスでき、非staticとstaticがある。 |
| ローカルクラス | メソッド内に定義されたネストクラス。アクセス修飾子・staticは付けられず、finalまたは事実上finalなローカル変数・引数にアクセスできる。 |
| 事実上final（effectively final） | JDK 8以降、finalキーワードが無くても一度も値が変更されないローカル変数・引数はfinalとみなされ、ローカルクラスや匿名クラスから参照可能。 |
| 匿名クラス | 名前を持たないネストクラス。`new クラス名() { ... }` や `new インタフェース名() { ... }` の形で定義と同時にインスタンス化する。 |
| 関数型インタフェース | 抽象メソッドが1つだけ定義されているインタフェース。defaultメソッドやstaticメソッドはいくつ含まれていてもよい。 |
| Predicate<T> | java.util.functionパッケージの関数型インタフェース。1つの引数を受け取りbooleanを返す抽象メソッド `boolean test(T t)` を持つ。 |
| Consumer<T> / Supplier<T> | java.util.functionの関数型インタフェース。Consumer<T>は引数を受け取り結果を返さない操作、Supplier<T>は結果を供給する操作を表す。 |
| ラムダ式 | Java 8で導入された関数型インタフェースを簡潔に実装するための記法。基本形は `(型 引数) -> { 処理; return 戻り値; }`。 |

## ✍️ 自分のメモ

> ここに分からなかった点・覚えたいことを書く
