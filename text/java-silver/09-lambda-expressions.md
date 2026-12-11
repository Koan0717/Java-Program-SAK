# Java Silver 対策講座 / 9. ラムダ式

- **教科書**: Java Silver 対策講座
- **シラバス区分**: JavaSilver対策講座
- **対応回次**: 第9回
- **ページ数**: 20 ページ
- **取得日時**: 2026-12-10T07:27:32.668Z
- **URL**: https://app.bookns.jp/
- **学習リンク**: [📘 単元勉強ノート](../../notes/java-silver/09-lambda-expressions.md) ｜ [📝 確認問題](../../quiz/java-silver-quiz.md)

## 📌 単元の概要

Java 8で導入されたラムダ式を理解するための前提知識として、ネストクラス（非static/static）、ローカルクラス、匿名クラス、関数型インタフェース（Predicate/Consumer/Supplier等）を順に学ぶ単元です。さらに、ラムダ式の基本構文とJava Silver試験で頻出の省略記法ルール（型名省略・()省略・{}とreturnの同時省略）を正確に押さえます。

## 📑 節一覧

1. **9-1. ポイント**（p.1 / 1枚）
2. **9-2. ネストクラス**（p.2〜6 / 5枚）
3. **9-3. ローカルクラス**（p.7〜9 / 3枚）
4. **9-4. 匿名クラス**（p.10〜12 / 3枚）
5. **9-5. 関数型インタフェース**（p.13 / 1枚）
6. **9-6. ラムダ式**（p.14〜15 / 2枚）
7. **9-7. ラムダ式の省略記法**（p.16〜19 / 4枚）
8. **9-8. まとめ**（p.20 / 1枚）

---

## 9-1. ポイント

### ページ 1：第8章 ラムダ式 - この章のポイント

第8章では、ラムダ式について学びます。
ラムダ式とはインターフェースを実装する際の実装方法の一つです。ラムダ式を扱うためにネストクラスや匿名クラス、関数型インタフェースについても学びます。

ポイント!!
・ネストクラスとは
・匿名クラスとは
・ラムダ式とは
・ラムダ式の書き方

## 9-2. ネストクラス

### ページ 2：第8章 ラムダ式 - ラムダ式・ネストクラス・匿名クラス・関数型インタフェース概要

■ラムダ式
ラムダ式とは、Java 8から利用できるようになった記述方法です。関数型インタフェースを実装する際に使う記述方法です。ラムダ式を扱うためにはネストクラスや匿名クラス、関数型インタフェースについて知る必要があります。

■ネストクラス
ネストクラスとは、クラスの中に定義されたクラスです。

■匿名クラス
匿名クラスとは、ネストクラスの一種です。

■関数型インタフェース
関数型インタフェースとはインタフェースの一種で、抽象メソッドが1つだけ定義されているインタフェースです。staticメソッドやdefaultメソッドはいくつ含まれていても構いません。
※defaultメソッド：インタフェース内に記述されるメソッドで、処理内容の記述が可能なメソッドです。インタフェースの実装時にオーバーライドしなかった場合、インタフェース内で定義した処理を実行するメソッドです。
※インタフェースのstaticメソッド：Java 8からはインタフェース内にもstaticメソッドを定義できるようになりました。

### ページ 3：第8章 ラムダ式 - ネストクラスの定義と特徴

これまでに説明してきた全てのクラスは、トップレベルクラスと呼ばれるカテゴリに分類されます。Javaでは、トップレベルクラスの内部にクラスを定義することもできます。このような種類のクラスをネストクラスと呼びます。
ネストクラスは、他のクラスのメンバ（変数やメソッドと同様）です。また、ネストクラスと外部クラスに同じ名前を付けることはできません。

●メソッドのコードブロック内で宣言されたネストクラスは、ローカルクラスとも呼ばれ、ブロックのスコープ内の任意のfinalなローカル変数にアクセスできる。
●ネストクラスは、自身が外部クラスのメンバであるため、privateメンバを含めて外部クラスのメンバに制限なくアクセスできる。
●staticなネストクラスは、staticなメンバやstaticイニシャライザを持つことができるが、ローカルクラスは持つことができない。
●ネストクラスは、他のクラスと同様、かつ同じ意味で、abstractまたはfinalとして宣言できる。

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

### ページ 4：第8章 ラムダ式 - 非staticなネストクラスの使用例 (Sample8_1.java 前半)

非staticなネストクラスの使用例（Sample8_1.java 前半）。外部クラスのインスタンス `mt` を使って `MyTopLevel.MyInner inner = mt.new MyInner();` のようにインスタンス化する。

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

### ページ 5：第8章 ラムダ式 - 非staticなネストクラスの使用例 実行結果 (Sample8_1.java 後半)

Sample8_1.java 後半および実行結果：
From Top level class
From external class

```
  // ネストクラスの定義
  class MyInner {
    public void accessInner(String st) {
      System.out.println(st);
    }
  }
}
```

### ページ 6：第8章 ラムダ式 - staticなネストクラスの使用例 (Sample8_2.java)

staticなネストクラスの使用例（Sample8_2.java）。外部クラスをインスタンス化せずに `new MyTopLevelS.StaticNested()` で直接インスタンス化できる。

○実行結果
From Top level class
From external class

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

## 9-3. ローカルクラス

### ページ 7：第8章 ラムダ式 - ローカルクラス

ローカルクラスとは、あるクラスのメソッド内に定義したネストクラスのことです。
特定のメソッドでしか使用されないクラスを定義する場合など、ローカルクラスを定義すると、コードの可読性が向上します。

・ローカルクラスは、メソッド内で定義されるため、メソッド内でのみ有効になります。
・ローカルクラスは外部クラスのメンバという扱いではないため、アクセス修飾子を付けることはできず、staticにすることもできません。
・ローカルクラスで定義したメソッドの中から外部クラスのどの変数にもアクセス可能です。
・ローカルクラスが定義されているメソッド内の変数や引数は、final指定されていなければアクセスできません。
・JDK 8ではfinal指定が無くても値が変更されなければ事実上final（effectively final）とみなされ、ローカルクラスが定義されているメソッド内の変数や引数にもアクセスできるようになりました。ただし、その変数や引数が変更されるとコンパイルエラーとなります。

```
class <外部クラス名> {
  void funcX(...) {
    class <ネストクラス名> {
      void funcX(...) { ... }
    }
  }
}
```

### ページ 8：第8章 ラムダ式 - ローカルクラスの使用例 (Sample8_3.java 前半)

ローカルクラスの使用例（Sample8_3.java 前半）。外部クラスのフィールド `outerVal`、finalな引数 `param1`・変数 `x`、事実上finalな引数 `param2`・変数 `y` にローカルクラス `LocalInner` からアクセスしている。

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

### ページ 9：第8章 ラムダ式 - ローカルクラスの使用例 実行結果 (Sample8_3.java 後半)

Sample8_3.java 後半および実行結果：
outerVal : outerVal
x        : 10
y        : 20
param1   : param1
param2   : param2

27行目や28行目のコメントアウトを外すとLocalInnerクラスのmethod()メソッド内でコンパイルエラーが発生します。事実上finalとみなせていた y や param2 の値が変更されたことで、finalとみなせなくなってしまうためです（一方、外部クラスのインスタンス変数 outerVal は変更してもエラーにならない）。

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

## 9-4. 匿名クラス

### ページ 10：第8章 ラムダ式 - 匿名クラス (Sample8_4.java 1/3)

匿名クラスとは、名前を持たないネストクラスのことです。
メソッド内でクラスを定義しつつ、そのままインスタンス化し利用します。

構文：
new <クラス名>() { ... }
new <インタフェース名>() { ... }

匿名クラスはあるクラスを1度だけ定義し、それ以降で定義・利用する必要がない場合に有効です。
既存クラスのサブクラスか、インタフェースを実装するクラスとして定義します。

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

### ページ 11：第8章 ラムダ式 - 匿名クラスの使用例 (Sample8_4.java 2/3)

Sample8_4.java 2/3。AnonymitySuperをスーパークラスとした匿名クラスを定義し、display()メソッドをオーバーライドしている。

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

### ページ 12：第8章 ラムダ式 - 匿名クラスの使用例 実行結果 (Sample8_4.java 3/3)

Sample8_4.java 3/3 および実行結果：
Create the Inner class object.
This is Anonymous Class.
finalStr : final variable.
size     : 5
str : local variable

※ローカル変数 str は final 指定ではないが、値が変更されていないため（事実上final）JDK 8以降は実行可能。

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

## 9-5. 関数型インタフェース

### ページ 13：第8章 ラムダ式 - 関数型インタフェース

関数型インタフェースとはインタフェースの一種で、抽象メソッドが1つだけ定義されています。
staticメソッドやdefaultメソッドが含まれていても構いません。また、Objectクラスに定義されているpublicメソッドがインタフェース内に抽象メソッドとして定義されていても構いません。
Oracleが提供しているjava.util.functionパッケージには多数の関数型インタフェースが定義されています。

java.util.functionパッケージに定義されている関数型インタフェース（一部）：
・Consumer<T>：単一の入力引数を受け取って結果を返さないオペレーションを表します。
・Predicate<T>：1つの引数の述語（boolean値関数）を表します。
・Supplier<T>：結果のサプライヤを表します。

OracleのJava SE 8 Programmer I（日本語）のテスト内容チェックリストには「Predicate式を返す簡単なラムダ式を記述する」と書かれているため、Predicateインタフェースの使い方を押さえておくと良い。

## 9-6. ラムダ式

### ページ 14：第8章 ラムダ式 - ラムダ式とPredicateインタフェース

ラムダ式とは、Java 8から利用できるようになった記述方法です。ラムダ式で記述できるのは関数型インタフェースの形をしているものです。
java.util.function.Predicate<T> インタフェースの抽象メソッドは `boolean test(T t);` 1つであり、他にも以下のdefaultメソッドやstaticメソッドが定義されている：
・default Predicate<T> and(Predicate<? super T> other)：短絡論理積を表す合成述語を返す
・static <T> Predicate<T> isEqual(Object targetRef)：Objects.equals(Object, Object)に従って等しいかテストする述語を返す
・default Predicate<T> negate()：論理否定を表す述語を返す
・default Predicate<T> or(Predicate<? super T> other)：短絡論理和を表す合成述語を返す
・boolean test(T t)：指定された引数でこの述語を評価する

```
public interface Predicate<T> {
  boolean test(T t);
  // (省略)
}
```

### ページ 15：第8章 ラムダ式 - ラムダ式の基本構文と使用例 (Sample8_5.java)

関数型インタフェースをラムダ式で実装する基本構文：
(引数の型名 抽象メソッドの引数名) -> {
  処理内容;
  return 戻り値;
}

lambda式を利用して実装した例（Sample8_5.java）の実行結果：
true
false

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

## 9-7. ラムダ式の省略記法

### ページ 16：第8章 ラムダ式 - ラムダ式の省略記法①（引数の型名省略）

ラムダ式には記述を省略する方法があります。
・引数の型名を省略することが可能：` (抽象メソッドの引数名) -> { return 戻り値; } `
・ただし、引数が2つ以上ある場合には、一部の引数の型名のみ省略することは不可能です。省略する場合は、すべての引数の型名を省略します。
例：`(int a, b) -> { 処理内容 }` はコンパイルエラー。

```
// aの型名は省略せず、bの型名のみ省略しているのでエラー
// (int a, b) -> {
//   処理内容
// }
```

### ページ 17：第8章 ラムダ式 - ラムダ式の省略記法②（{}とreturnの同時省略）

・処理内容がreturn文のみの場合、{}とreturnキーワードを同時に省略してもよい：
  `(抽象メソッドの引数名) -> 戻り値;`
・注意点として、処理がreturn文だけの場合でもreturnキーワードだけを省略したり、{}だけを省略することはできません。省略を行う場合、必ず{}とreturnの両方を省略する必要があります。
  - `(抽象メソッドの引数名) -> { 戻り値; }` → returnが無いためエラー
  - `(抽象メソッドの引数名) -> return 戻り値;` → {}が無いのにreturnがあるためエラー

```
// 省略OK:
// (抽象メソッドの引数名) -> 戻り値;
// エラー例1（{}があるのにreturnが無い）:
// (抽象メソッドの引数名) -> { 戻り値; }
// エラー例2（{}が無いのにreturnがある）:
// (抽象メソッドの引数名) -> return 戻り値;
```

### ページ 18：第8章 ラムダ式 - ラムダ式の省略記法③（void・1行処理・引数の()省略）

・戻り値が無い場合（戻り値がvoid型の場合）はreturn文を省略できる。
・抽象メソッドの処理内容が1行だけの場合、{}は省略してもよい：`(抽象メソッドの引数名) -> 処理内容;`
・引数が1つだけの場合、引数の部分の()は省略してもよい。その場合、型名は必ず省略する。（ただし、引数が2つ以上の場合や引数が無い場合は()の省略はできない。）
  - `a, b -> { 処理内容 }` → 引数が2つ以上なのでエラー
  - `int a -> { 処理内容 }` → ()を省略したのに型名を書いているのでエラー

```
// 引数が1つだけのとき()省略OK（型名も必ず省略）:
// 抽象メソッドの引数名 -> { 処理内容; }
// エラー例:
// a, b -> { 処理内容 }
// int a -> { 処理内容 }
```

### ページ 19：第8章 ラムダ式 - ラムダ式の省略記法まとめと使用例 (Sample8_6.java)

省略記法のまとめ：
・{}があるときは、複数の処理を記述できる。戻り値を戻すためにはreturnキーワードが必須。
・{}がないときは、1つの処理しか書けない。戻り値を戻す場合、returnキーワードは省略する。記述するとコンパイルエラー。
・引数の型名は省略可能。省略する場合はすべての引数の型名を省略する。
・引数が1つしかない場合、()を省略可能で、その場合は型名は必ず省略する。それ以外の場合は()は必ず書く。

Sample8_6.java の実行結果：
true
false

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

## 9-8. まとめ

### ページ 20：第8章 ラムダ式 - 第8章のまとめ

第8章のまとめ

・ネストクラス － トップレベルクラスの中に定義されたクラスのこと。
・匿名クラス － 名前を持たないネストクラス。使うときにその場で実装する。
・関数型インタフェース － 抽象メソッドを1つだけ持っているインタフェースのこと。
・ラムダ式 － 関数型インタフェースを実装するための方法のひとつ。
・ラムダ式の省略記法 － ラムダ式を記述する際に可能な省略。

