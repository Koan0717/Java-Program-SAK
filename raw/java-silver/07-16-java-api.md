# 7-16. Java API

## スライド 1: Java APIとjava.lang.Objectクラス
### Java API
**Java API（Application Program Interface）**とは、Java言語が提供するライブラリ（言語規約）のことです。
プログラムを効率よく作成できるよう、機能を部品化し提供しています。

- **`java.lang.Object`クラス**：Javaクラス階層を構成するルート（最上階層）となるクラス。全てのクラスは`Object`クラスの配下に位置し、`extends`を記述しなくても暗黙的に継承される。

[図解] 階層構造（ツリー構造）：最上階層のルート「`Java.lang.Object`」から下へ枝分かれして、独自に定義した「クラスA」「クラスB」「クラスC」がぶら下がる構造図。

## スライド 2: Objectクラスの主なメソッドとequals()使用例（前半）
| メソッド名 | 説明 |
|---|---|
| `boolean equals(Object obj)` | 自オブジェクトと`obj`を比較し、同じオブジェクト（参照先）であれば`true`を返す。 |
| `final Class<?> getClass()` | このオブジェクトの実行時クラスを返す。 |
| `int hashCode()` | オブジェクトのハッシュコード値を返す。 |
| `String toString()` | オブジェクトの文字列表現を返す。 |

```java
public class Sample6_17 {
    public static void main(String[] args) {
        String str1 = "こんにちは";
        String str2 = "こんにちは";

        System.out.println("str1 == str2");
        if (str1 == str2) {
```

## スライド 3: equals()メソッド使用例（Sample6_17.java 中盤）
```java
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

## スライド 4: equals()メソッド使用例（Sample6_17.java 後半・実行結果）
```java
        System.out.println("obj1.equals(obj2)");
        if (obj1.equals(obj2)) {
            System.out.println("等しい");
        } else {
            System.out.println("等しくない");
        }
    }
}
```
○ `Sample6_17.java`の実行結果
```text
str1 == str2
等しい
str1.equals(str2)
等しい

obj1 == obj2
等しくない
obj1.equals(obj2)
等しい
```

## スライド 5: == と equals() の違いの解説
[図解] `obj1` と `obj2` がそれぞれ別々の「こんにちは」オブジェクトを参照している図（「それぞれオブジェクトを生成します。」）。

- `obj1 == obj2`（等しくない）：文字列ではなく**参照先**を比較しているため。
- `obj1.equals(obj2)`（等しい）：`String`クラスのメソッドで、**参照している文字列の内容**が同じかを判断するため。
- 参照型の文字列を比較する際は、**`.equals()`メソッド**を使うようにしましょう。

## スライド 6: java.lang.Mathクラスの定数とメソッド
`java.lang.Math`クラスは数学計算や定数をまとめたライブラリ。定数とメソッドはすべて`static`のためインスタンス化せずに利用可能。

| 定数 | 説明 |
|---|---|
| `static final double E` | 自然対数の底eに最も近い値を`double`型で返す。 |
| `static final double PI` | 円周とその直径の比piを`double`型で返す。 |

| メソッド名 | 説明 |
|---|---|
| `static int max(int x, int y)` | `x`と`y`の値のうち大きい方を返す。 |
| `static int min(int x, int y)` | `x`と`y`の値のうち小さい方を返す。 |
| `static double random()` | `0.0`以上で、`1.0`未満の正の符号のついた`double`値を返す。 |
| `static int abs(int a)` | `int`型`a`の絶対値を返す。 |
| `static double pow(double x, double y)` | `x`を`y`で累乗した値を返す。 |

## スライド 7: Mathクラス使用例（Sample6_18.java）
```java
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
○ `Sample6_18.java`の実行結果
```text
Math.PI = 3.141592653589793
Math.E  = 2.718281828459045
Math.max(a, b) = 10
Math.min(a, b) = -5
Math.random()  = 0.2872350461474047
Math.abs(b) = 5
Math.pow(a, b) = 1.0E-5
```
※`Math.random()`メソッドは実行するたび値が変わります。

## スライド 8: 配列に関係するメソッド
| クラス名 | メソッド名 | 説明 |
|---|---|---|
| `System` クラス | `static void arraycopy(Object src, int srcPos, Object dest, int destPos, int length)` | 指定位置から開始するソース配列から転送先配列の指定位置へ指定要素数をコピーする。 |
| `Class` クラス | `boolean isArray()` | この`Class`オブジェクトが配列かどうかを判定し、配列なら`true`を返す。 |
| `ArrayList` クラス | `Object[] toArray()` | リスト内のすべての要素を元に配列を返す。 |
