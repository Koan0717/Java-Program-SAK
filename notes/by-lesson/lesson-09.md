# 📗 第9回：[Java Silver] 例外処理 ラムダ式 まとめノート

> [📚 総合目次](../../README.md) ｜ [📝 第9回 確認問題](../../quiz/by-lesson/lesson-09-quiz.md)

## ✅ この回の学習成果チェックリスト

- [ ] 例外処理の必要性を理解し、記述方法を把握していること。
- [ ] 匿名クラスの記法からラムダ式の記法に変換できること。

## 📘 Java Silver 対策講座 / 8. 例外処理

> [📄 完全テキスト](../../text/java-silver/08-exception-handling.md) ｜ [📘 単元別ノート](../java-silver/08-exception-handling.md)

### 📌 単元要約

Javaにおける例外の仕組みと階層構造（Throwable、Error、Exception、RuntimeException）およびchecked例外とunchecked例外の違いを学ぶ単元です。try-catch-finallyブロック、複数catchの記述順、throws/throwの使い方、オーバーライド時のthrows制約、Java SE 7以降のマルチキャッチまで、Java Silver試験で頻出のルールを網羅します。

### 📝 要点サマリー

- 例外クラスのルートはThrowableで、Error・RuntimeException系はunchecked例外（処理任意）、それ以外のException系はchecked例外（処理必須）
- 代表的な標準例外：Error系（StackOverflowError等）、RuntimeException系（NullPointerException, ArithmeticException, ArrayIndexOutOfBoundsException等）、checked系（IOException, ClassNotFoundException等）
- try-catchで例外を捕捉し、finallyブロックには例外発生の有無にかかわらず必ず実行したい処理（リソース解放等）を記述する（ただしSystem.exit()呼出時などは実行されない）
- 複数のcatchブロックで継承関係がある場合は、必ずサブクラスからスーパークラスの順に記述する（逆順はコンパイルエラー）
- throwsはメソッド宣言に記述して例外処理を呼び出し元に委譲し、throwはメソッド内で例外オブジェクトを明示的にスローする
- オーバーライド時のthrowsは、親メソッドと同じ例外・そのサブクラス・throwsなし・RuntimeException系のみ許可（親より広いchecked例外や無関係なchecked例外はNG）
- マルチキャッチ（catch (A | B e)）では、継承関係のある例外クラス同士を | で列記するとコンパイルエラーになる

### 💻 重要コマンド・コード例

**ページ6（第7章 例外処理 - 独自例外クラスの定義）**

```
【修飾子】 class クラス名 extends Exception {}
```

**ページ7（第7章 例外処理 - tryブロックとcatchブロック）**

```
try {
  // 例外が発生する可能性がある文;
  ...
} catch (例外クラス 変数名) {
  // 例外が発生したときに行う処理
}
```

**ページ8（第7章 例外処理 - try-catchブロックの使用例 (Sample7_1.java)）**

```
public class Sample7_1 {
  public static void main(String[] args) {
    int x = 15;
    int y = 0;
    try {
      System.out.println("x / y: " + x / y); // ArithmeticExceptionが発生します。
      System.out.println("x * y: " + x * y); // この処理は実行されません。
    } catch (ArithmeticException ae) {
      System.out.println("発生した例外: " + ae);
    }
    System.out.println("x - y: " + (x - y)); // try-catch範囲外なので実行されます
  }
}
```

**ページ9（第7章 例外処理 - finallyブロック）**

```
finally {
  // 必ず実行したい処理;
  ...
}
```

**ページ9（第7章 例外処理 - finallyブロック）**

```
public class Sample7_2 {
  public static void main(String[] args) {
    int x = 15;
    int y = 0;
    try {
      System.out.println("x / y: " + x / y); // ArithmeticExceptionが発生します。
      System.out.println("x * y: " + x * y); // 実行されません
```

**ページ10（第7章 例外処理 - finallyブロックの使用例と例外ケース (Sample7_2.java)）**

```
} catch (ArithmeticException ae) {
      System.out.println("発生した例外: " + ae);
    } finally {
      System.out.println("finallyブロック。必ず実行されます。 ");
    }
    System.out.println("x - y: " + (x - y));
  }
}
```

**ページ12（第7章 例外処理 - 複数のcatchブロックの使用例 (Sample7_3.java)）**

```
public class Sample7_3 {
  public static void main(String[] args) {
    int[] x = { 0, 1, 2, 3, 4 };
    try {
      System.out.println("x[6]: " + x[6]);
      System.out.println("x[3]: " + x[3]);
    } catch (ArithmeticException ae) { // 算術演算の例外
      System.out.println("発生した例外: " + ae);
    } catch (ArrayIndexOutOfBoundsException oe) {
      // 配列の例外（要素数やインデックスが負など）
      System.out.println("Array index out of bound! ");
    } catch (IndexOutOfBoundsException ie) { // 配列などで範囲外である
      System.out.println("Some kind of index out of bound! ");
    } finally {
      System.out.println("Finally block must be executed!");
    }
    System.out.println("x[0]: " + x[0]);
  }
}
```

**ページ14（第7章 例外処理 - throwsキーワードの使用方法）**

```
【修飾子】 戻り値の型 メソッド名 (引数リスト) throws 例外クラス1, 例外クラス2 {
  // 処理
}
```

**ページ15（第7章 例外処理 - throwsの転送ルール）**

```
void callingMethod() throws IOException {
  calledMethod();
}
void calledMethod() throws IOException {
  throw new IOException();
}
```

**ページ16（第7章 例外処理 - throwキーワード）**

```
throw new IOException();
```

**ページ16（第7章 例外処理 - throwキーワード）**

```
IOException e = new IOException();
throw e;
```

**ページ17（第7章 例外処理 - throwキーワードの使用例 (Sample7_4.java 前半)）**

```
public class Sample7_4 {
  public static void main(String[] args) {
    double x = 15.0;
    double y = 0.0;
    try {
      Sample7_4 obj = new Sample7_4();
      double z = obj.doubleDivide(x, y);
      System.out.println("x / y: " + z);
    } catch (ArithmeticException ae) {
      System.out.println("----発生した例外----");
      System.out.println(ae);
    }
    System.out.println("x - y: " + (x - y));
  }
  double doubleDivide(double x, double y) {
    if (y == 0.0) {
      throw new ArithmeticException( // 例外のオブジェクトを作成します。
        "数字は0では割れません。 ");
    } else {
```

**ページ18（第7章 例外処理 - throwキーワードの使用例 実行結果 (Sample7_4.java 後半)）**

```
return x / y;
    }
  }
}
```

**ページ21（第7章 例外処理 - オーバーライドするメソッドでの例外の使用例 (Sample7_5.java 前半)）**

```
import java.io.*;
class Sample7_5 {
  // オーバーライド対象メソッド
  // IOExceptionをthrowsしていることに注意する
  public void someMethod() throws IOException {}
}
class Sample7_5_1 extends Sample7_5 {
  // スーパークラスと同じIOExceptionをthrowsしているのでOK
  public void someMethod() throws IOException {}
}
class Sample7_5_2 extends Sample7_5 {
  // throwsをしていないのでOK
  public void someMethod() {}
}
class Sample7_5_3 extends Sample7_5 {
  // EOFExceptionとFileNotFoundExceptionはIOExceptionのサブクラスであるためOK
  public void someMethod() throws EOFException, FileNotFoundException {}
}
```

**ページ22（第7章 例外処理 - オーバーライドするメソッドでの例外の使用例 (Sample7_5.java 後半)）**

```
class Sample7_5_4 extends Sample7_5 {
  // ClassNotFoundExceptionはIOExceptionと継承関係がないためNG
  public void someMethod() throws ClassNotFoundException {}
}
class Sample7_5_5 extends Sample7_5 {
  // ExceptionはIOExceptionのスーパークラスであるためNG
  public void someMethod() throws Exception {}
}
class Sample7_5_6 extends Sample7_5 {
  // ClassNotFoundExceptionはIOExceptionと継承関係がないためNG
  public void someMethod() throws IOException, ClassNotFoundException {}
}
class Sample7_5_7 extends Sample7_5 {
  // 実行時例外は許可
  public void someMethod() throws RuntimeException {}
}
```

**ページ23（第7章 例外処理 - 例外処理のマルチキャッチ）**

```
public class Sample {
  public static void main(String args[]) {
    try {
      System.out.println( 10 / 0 );              // ArithmeticException 発生
      FileReader rf = new FileReader("aaa");   // FileNotFoundException 発生
    } catch (FileNotFoundException | ArithmeticException e) {
      System.out.println(e.getMessage());
    }
  }
}
```

**ページ23（第7章 例外処理 - 例外処理のマルチキャッチ）**

```
try {
  // 途中省略
} catch (FileNotFoundException | IOException | ArithmeticException e) {  } // コンパイルエラー
```

### 📖 重要用語の解説

| 用語 | 意味・解説 |
|---|---|
| Throwable | Javaのすべての例外・エラークラスのルート（基底）クラス。printStackTrace()やgetMessage()を提供する。 |
| checked例外（チェックされる例外） | RuntimeException以外のExceptionのサブクラス（IOException, FileNotFoundException等）。コンパイル時にtry-catchまたはthrowsが必須。 |
| unchecked例外（非チェック例外） | ErrorおよびRuntimeExceptionとそのサブクラス。例外処理の記述は任意。 |
| RuntimeException（実行時例外） | NullPointerException, ArithmeticException, ArrayIndexOutOfBoundsException, ClassCastException, NumberFormatExceptionなどの基底クラス。 |
| try-catchブロック | 例外が発生し得る処理をtryで囲み、発生した例外をcatchで捕捉して回避処理を行う構文。 |
| finallyブロック | 例外発生の有無にかかわらず必ず実行されるブロック。リソース解放などに使う（System.exit()時は実行されない）。 |
| throws | メソッド宣言に記述し、メソッド内で発生し得る例外の処理を呼び出し元へ委譲（転送）するキーワード。 |
| throw | メソッド内で `throw new 例外クラス();` のように明示的に例外オブジェクトをスローするキーワード。 |
| マルチキャッチ | Java SE 7以降で導入された、1つのcatchブロックで `\|`（パイプ）区切りで複数例外を捕捉する構文。継承関係のある例外は併記不可。 |
| printStackTrace() / getMessage() | Throwableクラスが提供するメソッド。printStackTrace()は発生箇所の追跡情報を出力し、getMessage()はエラーメッセージを返す。 |

### ✍️ 自分のメモ

> ここに分からなかった点・覚えたいことを書く

## 📘 Java Silver 対策講座 / 9. ラムダ式

> [📄 完全テキスト](../../text/java-silver/09-lambda-expressions.md) ｜ [📘 単元別ノート](../java-silver/09-lambda-expressions.md)

### 📌 単元要約

Java 8で導入されたラムダ式を理解するための前提知識として、ネストクラス（非static/static）、ローカルクラス、匿名クラス、関数型インタフェース（Predicate/Consumer/Supplier等）を順に学ぶ単元です。さらに、ラムダ式の基本構文とJava Silver試験で頻出の省略記法ルール（型名省略・()省略・{}とreturnの同時省略）を正確に押さえます。

### 📝 要点サマリー

- ネストクラスは外部クラスのprivateメンバにもアクセス可能。非staticは `mt.new MyInner()`、staticは `new MyTopLevelS.StaticNested()` でインスタンス化する
- ローカルクラスはメソッド内でのみ有効で、アクセス修飾子やstaticは付与不可。メソッド内のローカル変数・引数はfinalまたは事実上final（JDK 8以降）のみアクセス可能
- 匿名クラスは名前を持たないネストクラスで、`new クラス名/インタフェース名() { ... }` の形で定義と同時にインスタンス化する
- 関数型インタフェースは抽象メソッドが1つだけのインタフェース（default/staticメソッドやObjectクラスのpublicメソッドは含まれてよい）
- java.util.functionの代表例：Predicate<T>（boolean test(T t)）、Consumer<T>（引数を受け取り戻り値なし）、Supplier<T>（結果を供給）
- ラムダ式の型名省略：省略する場合はすべての引数の型名を省略する必要がある（一部だけ省略はエラー）
- ラムダ式の{}とreturn：処理がreturn文1行のみのとき{}とreturnを両方同時に省略できる（片方だけの省略はエラー）
- ラムダ式の()省略：引数が1つだけのとき()を省略できるが、その場合は型名も必ず省略する（引数0個・2個以上は()必須）

### 💻 重要コマンド・コード例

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

### 📖 重要用語の解説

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

### ✍️ 自分のメモ

> ここに分からなかった点・覚えたいことを書く
