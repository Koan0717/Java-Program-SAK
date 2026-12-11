# Java Silver 対策講座 / 8. 例外処理

- **教科書**: Java Silver 対策講座
- **シラバス区分**: JavaSilver対策講座
- **対応回次**: 第9回
- **ページ数**: 24 ページ
- **取得日時**: 2026-12-10T07:25:09.611Z
- **URL**: https://app.bookns.jp/
- **学習リンク**: [📘 単元勉強ノート](../../notes/java-silver/08-exception-handling.md) ｜ [📝 確認問題](../../quiz/java-silver-quiz.md)

## 📌 単元の概要

Javaにおける例外の仕組みと階層構造（Throwable、Error、Exception、RuntimeException）およびchecked例外とunchecked例外の違いを学ぶ単元です。try-catch-finallyブロック、複数catchの記述順、throws/throwの使い方、オーバーライド時のthrows制約、Java SE 7以降のマルチキャッチまで、Java Silver試験で頻出のルールを網羅します。

## 📑 節一覧

1. **8-1. ポイント**（p.1 / 1枚）
2. **8-2. 例外とは**（p.2 / 1枚）
3. **8-3. Javaの例外ツリー**（p.3 / 1枚）
4. **8-4. Javaの例外の仕組み**（p.4〜5 / 2枚）
5. **8-5. 独自例外クラス**（p.6 / 1枚）
6. **8-6. try-catchブロック**（p.7〜8 / 2枚）
7. **8-7. finallyブロック**（p.9〜10 / 2枚）
8. **8-8. 複数のcatchブロック**（p.11〜13 / 3枚）
9. **8-9. throws**（p.14〜15 / 2枚）
10. **8-10. throw**（p.16〜18 / 3枚）
11. **8-11. ライブラリ利用時の注意**（p.19 / 1枚）
12. **8-12. 例外の宣言**（p.20〜23 / 4枚）
13. **8-13. まとめ**（p.24 / 1枚）

---

## 8-1. ポイント

### ページ 1：第7章 例外処理 - この章のポイント

第7章では、例外処理を学びます。
例外処理は、アプリケーション実行中に予期せぬ現象を事前に制御しておくことです。

ポイント!!
・例外とは
・try - catchブロック
・finallyブロック
・throwsとthrow

## 8-2. 例外とは

### ページ 2：第7章 例外処理 - Javaの例外の仕組み（例外とは）

例外とは、アプリケーションの実行中に発生する予期せぬ現象です。
例外が発生することを「例外がスローされる」といい、例外により、プログラムの標準の実行制御フローが変更されています。
このようなメカニズムの主なメリットは、以下の通りです。
・プログラムの実行時に起こり得るエラーによって異常終了することを未然に防ぐこと
・正常処理と異常処理に分離することにより可読性が向上する

例外は、checked例外（チェック処理）とunchecked例外（非チェック処理）の2つに分けられます。
checked例外（チェック処理）は、データベースなどのJava実行環境以外での処理が原因で発生する例外のことです。この場合、例外処理を必ず行わなければなりません。
unchecked例外（非チェック処理）は、実行中のプログラム内で起きうる処理が原因で発生する例外のことです。この場合の例外処理は、必須ではありません。

[図解] 存在しないファイルにアクセスしようとしたプログラムに対し、ファイル側から矢印が返り「そんなファイルないよ!!」と例外が通知される様子。

## 8-3. Javaの例外ツリー

### ページ 3：第7章 例外処理 - Javaの例外ツリー

すべての例外クラスは階層ツリーにまとめられたクラスで表されます。
例外クラスは、3種類に分類されています。

[図解] 例外クラスの階層ツリー：
・Throwableクラス（例外クラスのルートクラス）
  ├ Errorクラス（unchecked例外・例外処理は任意）：Errorとそのサブクラス。アプリケーション側で処理できないエラー。
  └ Exceptionクラス
      ├ RuntimeExceptionクラス（unchecked例外・例外処理は任意）：RuntimeExceptionとそのサブクラス。配列要素数などのJVM内部で発生する例外クラスを継承。
      └ その他（checked例外・例外処理は必須）：ExceptionのサブクラスのうちRuntimeExceptionおよびそのサブクラス以外のクラス。ファイルの有無などをチェックし例外処理は必須になる。

## 8-4. Javaの例外の仕組み

### ページ 4：第7章 例外処理 - Javaでの例外の仕組み

Throwableクラスは例外ツリーのルートで、Javaにおけるすべての例外の基本クラスです。
ErrorクラスはJVM（Java仮想マシン）で発生します。通常、Errorクラスは、アプリケーション実行時のメモリ不足などの致命的なエラーを表現します。
ExceptionクラスはThrowableクラスから直接派生するサブクラスです。例外とはアプリケーション実行時にこのクラスの中で内部エラーが発生した場合に例外処理コードを記述しておくことで異常終了を回避します。
エラーの内容は数多く、ネットワークトラブルや配列の要素外にアクセスしてしまった場合、ファイルが指定したディレクトリに配置されていなかった場合などに発生します。

ただし、全ての例外処理に対し、必ず記述しなければいけない訳ではなく、処理した結果、発生する可能性のある例外のクラスが何かにより決定されます。
・コンパイル時に例外処理が必須：チェックされる例外
・実行時に発生する可能性が有り：実行時例外

■チェックされる例外
必ず例外処理をしなければならない例外のこと。例外処理はthrows句で宣言するかメソッドの本体内部でキャッチするか、またはその両方。

■実行時例外
RuntimeExceptionクラスの例外はプログラムのバグなどによって実行時に発生する例外。この場合、間違ったコードの結果発生するので正しいコードを作成する方が先決となります。

### ページ 5：第7章 例外処理 - 標準例外（表7-1 チェックされる例外と実行時例外のクラスの例）

表7-1 チェックされる例外と実行時例外のクラスの例

【Errorのサブクラス（実行時の例外・例外処理は任意）】
・ExceptionInInitializerError：staticイニシャライザで予想外の処理が行われた場合に発生します。
・StackOverflowError：アプリケーションでの再帰の回数が多すぎる場合に発生します。
・NoClassDefFoundError：読み込もうとしたクラスファイルが見つからない場合に発生します。

【RuntimeExceptionのサブクラス（実行時例外・例外処理は任意）】
・ArrayIndexOutOfBoundsException：不正なインデックスで要素にアクセスしようとした場合に発生します。
・ClassCastException：参照変数において間違ったキャストを行った場合に発生します。
・IllegalArgumentException：メソッドの引数に不正なものを使用した場合に発生します。
・IllegalStateException：メソッドの呼び出しが正しくない状態で行われた場合に発生します。
・NullPointerException：nullが代入されている参照変数に対して、メソッド呼び出しなどを行った場合に発生します。
・NumberFormatException：整数を表さない文字列を整数に変換しようとした場合などに発生します。
・IndexOutOfBoundsException：配列などのインデックスが範囲外の場合に発生します。
・ArithmeticException：ゼロで除算するなど算術計算で例外的条件になった場合に発生します。

【RuntimeException以外のExceptionのサブクラス（チェックされる例外・例外処理は必須）】
・IOException：入出力を行う場合に発生します。
・ClassNotFoundException：クラス名を表す文字列を引数にメソッドを使用して、クラスを読み込もうとしたが、そのクラスファイルが見つからない場合に発生します。

チェックされる例外は、例外を処理するためのコードを作成しなければなりません。実行時例外を処理するためのコードは任意です。

## 8-5. 独自例外クラス

### ページ 6：第7章 例外処理 - 独自例外クラスの定義

独自で例外クラスを定義することも可能です。一般的には、Exceptionクラスを継承したpublicなクラスとして定義します。
基本書式：【修飾子】 class クラス名 extends Exception {}

Exceptionクラスを継承することによって、スーパークラスのThrowableクラスが提供しているメソッドを引き継ぐことになります。Throwableクラスには例外からエラーメッセージを取り出すメソッド、エラーを追跡し発生箇所を特定するメソッドなどが提供されています。

表7-2 Throwableクラスのメソッド
・void printStackTrace()：エラーを追跡し発生箇所を特定します。
・String getMessage()：エラーメッセージを出力します。

```
【修飾子】 class クラス名 extends Exception {}
```

## 8-6. try-catchブロック

### ページ 7：第7章 例外処理 - tryブロックとcatchブロック

例外の原因となる操作（メソッド）が実行されると、例外がスローされます。
この例外をキャッチして処理する場合は、tryブロックとcatchブロックを使います。

tryブロックは例外が発生しそうな処理を囲みます。
catchブロックが実行されるのは対応するtryブロックの内側で発生した例外をキャッチする場合だけです。
チェックされる例外では、対応するcatchブロックがなく（tryブロックのみ）、メソッドがthrows句（後述）を使って例外をスローもしていないと、コンパイルエラーになります。

```
try {
  // 例外が発生する可能性がある文;
  ...
} catch (例外クラス 変数名) {
  // 例外が発生したときに行う処理
}
```

### ページ 8：第7章 例外処理 - try-catchブロックの使用例 (Sample7_1.java)

tryブロックとcatchブロックの使用例（Sample7_1.java）

○ Sample7_1.javaの実行結果
発生した例外: java.lang.ArithmeticException: / by zero
x - y: 15

ArithmeticExceptionとは0での除算等、計算で問題が発生した場合に投げられる例外です。
RuntimeExceptionクラスのサブクラスであるため、明示的にcatchやthrows指定する必要はありません。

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

## 8-7. finallyブロック

### ページ 9：第7章 例外処理 - finallyブロック

例外が発生しても必ず実行したい処理を行う際に使用します。
例）クリーンアップ処理でのリソース解放など

try-catchによる例外処理では、例外が発生しなければtryブロックの中の文が1行ずつ実行されcatchブロックに制御が移ることがありません。
しかし、例外が発生するとtryブロック内の残りの文はスキップされ、catchブロックに制御が移ります。
もし例外が発生してもしなくても、必ず行いたい処理がある場合、finallyブロックに記述するようにします。

finallyブロックの使用例（Sample7_2.java 前半）

```
finally {
  // 必ず実行したい処理;
  ...
}
```

```
public class Sample7_2 {
  public static void main(String[] args) {
    int x = 15;
    int y = 0;
    try {
      System.out.println("x / y: " + x / y); // ArithmeticExceptionが発生します。
      System.out.println("x * y: " + x * y); // 実行されません
```

### ページ 10：第7章 例外処理 - finallyブロックの使用例と例外ケース (Sample7_2.java)

Sample7_2.java 後半および実行結果：
発生した例外: java.lang.ArithmeticException: / by zero
finallyブロック。必ず実行されます。
x - y: 15

finallyブロックは実行されない場合もあります。
・例外がfinallyブロックの内側で発生する
・finallyブロックの実行前にSystem.exit()メソッドが呼び出される

※System.exit()メソッドとは、現在実行しているJVM（Java仮想マシン）を終了させるSystemクラスのメソッドです。引数が0なら通常終了、0以外の引数なら異常終了とします。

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

## 8-8. 複数のcatchブロック

### ページ 11：第7章 例外処理 - 複数のcatchブロック

複数のcatchブロックが定義されている場合、発生した例外と同じクラスもしくはそのスーパークラスがあるかないかを上から順に比較します。
ここでの注意点は、発生した例外をcatchブロックでキャッチする際にその例外クラスのスーパークラスでもキャッチできるということです。ただし、発生した例外ごとに適切な対応が異なる場合には不向きです。

catchブロックの規則：
・特定の例外に対しては、実行制御が最初に検出した1つの関連するcatchブロックしか実行されない。
・catchブロックで指定した例外クラス間に継承関係がある場合、記述する順番はサブクラスからとする。この規則から外れるとコンパイルエラーとなる。

[図解] Throwable → Exception / Error、Exception → RuntimeException / IOExceptionなど、RuntimeException → IndexOutOfBoundsException / NullPointerException の階層図と、下（サブクラス）から上（スーパークラス）へ向かう矢印で「catchはサブクラスからスーパークラスに向かって順番に行うこと」を示している。

### ページ 12：第7章 例外処理 - 複数のcatchブロックの使用例 (Sample7_3.java)

複数のcatchブロックの使用例（Sample7_3.java）。
ArithmeticException、ArrayIndexOutOfBoundsException（サブクラス）、IndexOutOfBoundsException（スーパークラス）の順にcatchブロックを記述している。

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

### ページ 13：第7章 例外処理 - 複数のcatchブロック 実行結果

○ Sample7_3.javaの実行結果
Array index out of bound!
Finally block must be executed!
x[0]: 0

## 8-9. throws

### ページ 14：第7章 例外処理 - throwsキーワードの使用方法

プログラムの中では、各メソッドの中でそれぞれ例外処理をするのではなく、メソッドの呼び出し元に例外処理を任すことができます。さらにtry-catchが各メソッドで同じ例外（重複）をさせないプログラムコードを記述するときにも使われます。
使用するキーワードがthrowsです。

メソッド内の処理によって複数の例外が発生する可能性があれば、throwsキーワードの後にクラス名をカンマ（,）区切りで記述します。
注意点としては、メソッドで例外を宣言しても、そのメソッドから必ず例外が発生しなくてはならないわけではない点です。しかし、チェックされる例外、もしくは明示的に例外をスローする場合は宣言しなければなりません。

メソッドが呼び出す別のメソッドがチェックされる例外をスローする場合は、呼び出し側のメソッドでチェックされる例外を「逃れる」か「キャッチする」かのいずれかを行います。
・例外を逃れる：メソッド本体内部にはtry-catchブロックがないという意味（throwsで呼び出し元へ転送）
・例外をキャッチする：メソッド本体内部にtry-catchブロックがあるという意味

```
【修飾子】 戻り値の型 メソッド名 (引数リスト) throws 例外クラス1, 例外クラス2 {
  // 処理
}
```

### ページ 15：第7章 例外処理 - throwsの転送ルール

以下のコードでは、callingMethod() メソッドはIOException の宣言もキャッチもしないにも関わらず、IOExceptionをスローする記述がある為に、コンパイルエラーとなります。

この問題の1つの修正方法としては、1行目を `void callingMethod() throws IOException {` に変更する方法があります。
そうすると、5行目で発生したIOExceptionはcallingMethod()メソッド側に転送され、さらにcallingMethod()メソッドの呼び出し元へIOExceptionを転送します。

メソッドがスローする可能性がある例外はすべて、throwsキーワードを使って宣言しなければなりません。
メソッドが呼び出す別のメソッドが例外をスローする場合、呼び出し元のメソッドはその例外をキャッチするかスローするか、またはその両方を行わなければなりません。

```
void callingMethod() throws IOException {
  calledMethod();
}
void calledMethod() throws IOException {
  throw new IOException();
}
```

## 8-10. throw

### ページ 16：第7章 例外処理 - throwキーワード

例外オブジェクトを作成し、例外を明示的に発生させたい（スローしたい）ときはthrowキーワードを使用します。
throwキーワードは例外クラスや独自例外クラスのどちらも任意の場所でスローすることができます。

構文：
throw new <例外クラス名>();
throw 例外オブジェクト;

```
throw new IOException();
```

```
IOException e = new IOException();
throw e;
```

### ページ 17：第7章 例外処理 - throwキーワードの使用例 (Sample7_4.java 前半)

throwキーワードの使用例（Sample7_4.java）。doubleDivideメソッド内で y == 0.0 のときに `throw new ArithmeticException("数字は0では割れません。 ");` で明示的に例外をスローしている。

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

### ページ 18：第7章 例外処理 - throwキーワードの使用例 実行結果 (Sample7_4.java 後半)

Sample7_4.java 後半および実行結果：
----発生した例外----
java.lang.ArithmeticException: 数字は0では割れません。
x - y: 15.0

```
      return x / y;
    }
  }
}
```

## 8-11. ライブラリ利用時の注意

### ページ 19：第7章 例外処理 - ライブラリ利用時の注意

使用するクラスによっては、例外処理の必須または任意かを判断することができます。

表7-3 ライブラリで提供されているコンストラクタ・メソッド
・(java.io) FileReaderクラスのコンストラクタ → FileNotFoundException（例外処理：必須）：ファイルを読み込むときに使用するコンストラクタです。このExceptionはRuntimeExceptionをスーパークラスに持たないため例外処理が必須です。
・(java.lang) Integerクラスのメソッド `public static int parseInt(String s)` → NumberFormatException（例外処理：任意）：整数を表す文字列をint型に変換するときに使用するメソッドです。
・(java.lang) Stringクラスのメソッド `public String repeat(int count)` → IllegalArgumentException（例外処理：任意）：文字列の内容を指定回数繰り返すときに使用するメソッドです。

## 8-12. 例外の宣言

### ページ 20：第7章 例外処理 - オーバーライドするメソッドでの例外の宣言

クラスはスーパークラスから継承したメソッドをオーバーライドできますが、その場合は、throwsで指定できる例外クラスに制限が課せられます。
サブクラスでスーパークラスのメソッドをオーバーライドする場合、元のメソッドがスローする例外（②）かそのサブクラス（①）でなければなりません。

[図解] スーパークラスの `メソッドA() throws 例外クラスX` に対し、サブクラスでは ①`throws 例外クラスXのサブクラス`、②`throws 例外クラスX`、③`throwsなし` の3パターンが許可される。

throwsの使用にあたってのルール：
・throwsは、スーパークラスのメソッドに指定した例外クラスとそのサブクラスに指定できます。
・RuntimeExceptionクラスとRuntimeExceptionのサブクラスは制約なしにthrowsに指定できます。
・スーパークラスのメソッドにthrowsがあっても、throwsを記述しなくても可能です。

### ページ 21：第7章 例外処理 - オーバーライドするメソッドでの例外の使用例 (Sample7_5.java 前半)

オーバーライドするメソッドでの例外の使用例（Sample7_5.java 前半）。
親クラスの `someMethod() throws IOException` に対して、同じ `IOException`（OK）、`throws` なし（OK）、サブクラスの `EOFException, FileNotFoundException`（OK）の例。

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

### ページ 22：第7章 例外処理 - オーバーライドするメソッドでの例外の使用例 (Sample7_5.java 後半)

Sample7_5.java 後半。
継承関係のない `ClassNotFoundException`（NG）、スーパークラスの `Exception`（NG）、`IOException, ClassNotFoundException`（NG）、および実行時例外の `RuntimeException`（OK）の例。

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

### ページ 23：第7章 例外処理 - 例外処理のマルチキャッチ

JavaSE 7 から、複数の例外をまとめてキャッチする「マルチキャッチ」が可能となりました。
ひとつのcatchブロックで各例外を「|」（パイプ）区切ることによって複数の例外をキャッチすることが可能です。

ただし、継承関係がある例外クラスを列記することはできません。
※IOException と FileNotFoundException は継承関係にあるため、`|` で列記するとコンパイルエラーとなります。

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

```
try {
  // 途中省略
} catch (FileNotFoundException | IOException | ArithmeticException e) {  } // コンパイルエラー
```

## 8-13. まとめ

### ページ 24：第7章 例外処理 - 第7章のまとめ

第7章のまとめ

・例外 － アプリケーションの実行中に発生する予期せぬ現象のこと。
・try - catchブロック － 例外が発生しそうな処理を事前に囲み、回避処理を行う方法。
・finallyブロック － 例外処理を行っても必ず実行する処理を記述するところ。
・throwsキーワード － 重複した例外処理をさせないためのキーワード。
・throwキーワード － 例外処理を行わせるためのキーワード。

