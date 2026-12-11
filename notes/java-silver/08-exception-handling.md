# 📘 Java Silver 対策講座 / 8. 例外処理 勉強ノート

> [📄 完全テキスト](../../text/java-silver/08-exception-handling.md) ｜ [📝 確認問題](../../quiz/java-silver-quiz.md) ｜ [第9回まとめ](../by-lesson/lesson-09.md)

## ✅ 学習成果チェックリスト（シラバス）

- [ ] 例外処理の必要性を理解し、記述方法を把握していること。
- [ ] 匿名クラスの記法からラムダ式の記法に変換できること。

## 📌 単元要約

Javaにおける例外の仕組みと階層構造（Throwable、Error、Exception、RuntimeException）およびchecked例外とunchecked例外の違いを学ぶ単元です。try-catch-finallyブロック、複数catchの記述順、throws/throwの使い方、オーバーライド時のthrows制約、Java SE 7以降のマルチキャッチまで、Java Silver試験で頻出のルールを網羅します。

## 📝 要点サマリー

- 例外クラスのルートはThrowableで、Error・RuntimeException系はunchecked例外（処理任意）、それ以外のException系はchecked例外（処理必須）
- 代表的な標準例外：Error系（StackOverflowError等）、RuntimeException系（NullPointerException, ArithmeticException, ArrayIndexOutOfBoundsException等）、checked系（IOException, ClassNotFoundException等）
- try-catchで例外を捕捉し、finallyブロックには例外発生の有無にかかわらず必ず実行したい処理（リソース解放等）を記述する（ただしSystem.exit()呼出時などは実行されない）
- 複数のcatchブロックで継承関係がある場合は、必ずサブクラスからスーパークラスの順に記述する（逆順はコンパイルエラー）
- throwsはメソッド宣言に記述して例外処理を呼び出し元に委譲し、throwはメソッド内で例外オブジェクトを明示的にスローする
- オーバーライド時のthrowsは、親メソッドと同じ例外・そのサブクラス・throwsなし・RuntimeException系のみ許可（親より広いchecked例外や無関係なchecked例外はNG）
- マルチキャッチ（catch (A | B e)）では、継承関係のある例外クラス同士を | で列記するとコンパイルエラーになる

## 💻 重要コマンド・コード例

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

## 📖 重要用語の解説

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

## ✍️ 自分のメモ

> ここに分からなかった点・覚えたいことを書く
