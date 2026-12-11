# Java Silver 対策講座 / 7-16. Java API

- **教科書**: Java Silver 対策講座
- **シラバス区分**: JavaSilver対策講座
- **対応回次**: 第8回
- **ページ数**: 8 ページ
- **取得日時**: 2026-12-10T07:21:35.025Z
- **URL**: https://app.bookns.jp/
- **学習リンク**: [📘 単元勉強ノート](../../notes/java-silver/07-16-java-api.md) ｜ [📝 確認問題](../../quiz/java-silver-quiz.md)

## 📌 単元の概要

Java APIはJavaが提供する標準ライブラリです。すべてのクラスのルートである java.lang.Object クラス（equals, getClass, hashCode, toString）と、文字列比較における ==（参照先比較）と equals()（文字列内容比較）の違い、インスタンス化不要で使える java.lang.Math クラス（PI, E, max, min, random, abs, pow）、さらに System.arraycopy() などの配列関連メソッドを学びます。

---

## 7-16. Java API

### ページ 1：Java APIとjava.lang.Objectクラス

■ Java API
Java API（Application Program Interface）とは、Java言語が提供するライブラリ（言語規約）のことです。
プログラムを効率よく作成できるよう、機能を部品化し提供しています。
※今回は、Silverで出題率の高いクラスとメソッドを説明します。

○ Java.lang.Objectクラスのメソッド
Javaクラス階層を構成するルートとなるクラスです（ルートとはルートディレクトリの略称です。階層構造にて最上階層を指します。）全てのクラスはObjectクラスの配下に位置します。extendsは使用する必要はありません。独自に定義したクラスは、Objectクラスを継承したクラスとなります。
Objectクラスで定義されているメソッドはどのクラスでも使用できます。

[図解] 階層構造（ツリー構造）：最上階層のルート「Java.lang.Object」から下へ枝分かれして、独自に定義した「クラスA」「クラスB」「クラスC」がぶら下がる構造図。

### ページ 2：Objectクラスの主なメソッドとequals()使用例（前半）

■ Java API
Objectクラスの主なメソッドは以下のとおりです。

[表6-3 Objectクラス]
・boolean equals(Object obj)：自オブジェクトとobjを比較し、同じオブジェクト（参照先）であればtrueで返します。
・final Class<?> getClass()：このオブジェクトの実行時にクラスを返します。
・int hashCode()：オブジェクトのハッシュコード値を返します。
・String toString()：オブジェクトの文字列表現を返します。

○ equals()メソッド
2つのオブジェクトを比較するメソッドです。等しければtrueを返します。
ただし、「==」演算子との違いには注意が必要です。

equals()メソッド使用例(Sample6_17.java) 前半

```
public class Sample6_17 {
    public static void main(String[] args) {
        String str1 = "こんにちは";
        String str2 = "こんにちは";

        System.out.println("str1 == str2");
        if (str1 == str2) {
```

### ページ 3：equals()メソッド使用例（Sample6_17.java 中盤）

Sample6_17.java の続き。リテラルで生成した str1・str2 を == と equals() で比較し、続いて new String() で別インスタンスとして生成した obj1・obj2 を == で比較するコード。

```
            System.out.println("等しい");
        } else {
            System.out.println("等しくない");
        }
        System.out.println("str1.equals(str2)");
        if (str1.equals(str2)) {
            System.out.println("等しい");
        } else {
            System.out.println("等しくない");
        }

        System.out.println(); // 改行

        String obj1 = new String("こんにちは");
        String obj2 = new String("こんにちは");

        System.out.println("obj1 == obj2");
        if (obj1 == obj2) {
            System.out.println("等しい");
        } else {
            System.out.println("等しくない");
        }
```

### ページ 4：equals()メソッド使用例（Sample6_17.java 後半・実行結果）

obj1.equals(obj2) の比較コードと Sample6_17.java の実行結果。

○ Sample6_17.javaの実行結果
str1 == str2
等しい
str1.equals(str2)
等しい

obj1 == obj2
等しくない
obj1.equals(obj2)
等しい

```
        System.out.println("obj1.equals(obj2)");
        if (obj1.equals(obj2)) {
            System.out.println("等しい");
        } else {
            System.out.println("等しくない");
        }
    }
}
```

### ページ 5：== と equals() の違いの解説

① 21行目で、オブジェクトを生成しています。
String obj1 = new String("こんにちは");
String obj2 = new String("こんにちは");

[図解] obj1 と obj2 がそれぞれ別々の「こんにちは」オブジェクトを参照している図（「それぞれオブジェクトを生成します。」）。

それぞれでオブジェクトを生成するため各変数が参照しているオブジェクトは異なります。

② 「==」と「.equals()」では比較しているところが異なります。
参照先のオブジェクトが異なるがサンプルプログラムの結果では、等しいと判断したものがありました。
まず、
  obj1 == obj2　：等しくない
です。これは、文字列を比較しているのではなく、参照先を比較しています。そのため「等しくない」と表示されます。
一方、
  obj1.equals(obj2)：等しい
は、文字列を比較しています。[equals()]は比較演算子ではなくStringクラスのメソッドです。
equals()メソッドは、参照している文字列が同じかどうかを判断します。そのため、「等しい」と判断されました。
参照型の文字列を比較する際は、「.equals()メソッド」を使うようにしましょう。

```
String obj1 = new String("こんにちは");
String obj2 = new String("こんにちは");
```

### ページ 6：java.lang.Mathクラスの定数とメソッド

○ Java.lang.Mathクラスのメソッド
指数関数、対数関数、三角関数など数学でよくみるような計算や定数をまとめた数学ライブラリのことです。
定数とメソッドはすべてstaticになっているためインスタンス化せずに利用することが可能です。
Mathクラスの定数は以下の2つです。

[表6-4 Mathクラスの定数一覧]
・static final double E：自然対数の底eに最も近い値をdouble型で返します。
・static final double PI：円周とその直径の比piをdouble型で返します。

[表6-5 主なMathクラスのメソッド一覧]
・static int max(int x, int y)：xとyの値のうち大きい方を返します。
・static int min(int x, int y)：xとyの値のうち小さい方を返します。
・static double random()：0.0以上で、1.0未満の正の符号のついたdouble値を返します。
・static int abs(int a)：int型aの絶対値を返します。
・static double pow(double x, double y)：xをyで累乗した値を返します。

### ページ 7：Mathクラス使用例（Sample6_18.java）

Mathクラス使用例(Sample6_18.java)
Math.PI, Math.E, Math.max, Math.min, Math.random, Math.abs, Math.pow を呼び出して結果を表示する例。

○ Sample6_18.javaの実行結果
Math.PI = 3.141592653589793
Math.E  = 2.718281828459045
Math.max(a, b) = 10
Math.min(a, b) = -5
Math.random()  = 0.2872350461474047
Math.abs(b) = 5
Math.pow(a, b) = 1.0E-5
※Math.random()メソッドは実行するたび値が変わります。

```
public class Sample6_18 {
    public static void main(String[] args) {
        int a = 10;
        int b = -5;
        System.out.println("Math.PI = " + Math.PI);
        System.out.println("Math.E  = " + Math.E);
        System.out.println("Math.max(a, b) = " + Math.max(a, b));
        System.out.println("Math.min(a, b) = " + Math.min(a, b));
        System.out.println("Math.random()  = " + Math.random());
        System.out.println("Math.abs(b) = " + Math.abs(b));
        System.out.println("Math.pow(a, b) = " + Math.pow(a, b));
    }
}
```

### ページ 8：配列に関係するメソッド

■ Java API
○ 配列に関係するメソッド
ArrayListも含め配列に関連したメソッドがあります。主なものは以下の表の通りです。

[表6-6 主な配列に関連するメソッド一覧]
・System クラス｜static void arraycopy(Object src, int srcPos, Object dest, int destPos, int length)：指定した位置から開始する指定ソース配列から転送先の配列の指定位置に配列をコピーします。（Object src：コピーする配列、int srcPos：コピー開始する位置、Object dest：コピー先の配列、int destPos：コピー先の配列の貼り付け位置、int length：コピーする要素数の長さ）
・Class クラス｜boolean isArray()：このClassオブジェクトが配列かどうかを判定します。配列の場合はtrueを返します。
・ArrayList クラス｜Object[] toArray()：リスト内のすべての要素を元に配列を返します。

```
System.arraycopy(Object src, int srcPos, Object dest, int destPos, int length)
```

