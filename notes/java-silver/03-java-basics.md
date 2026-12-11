# 📘 Java Silver 対策講座 / 3. Java基礎 勉強ノート

> [📄 完全テキスト](../../text/java-silver/03-java-basics.md) ｜ [📝 確認問題](../../quiz/java-silver-quiz.md) ｜ [第1回まとめ](../by-lesson/lesson-01.md)

## ✅ 学習成果チェックリスト（シラバス）

- [ ] Javaプログラムの実行
- [ ] オブジェクト指向で出てくる用語を覚える
- [ ] Java言語の特徴を把握する
- [ ] 基本データ型を覚える。
- [ ] 基本データ型とオブジェクト参照型の違いを説明できる。
- [ ] 演算子の使い方を理解する。
- [ ] Eclipseでの開発環境を用意できる

## 📌 単元要約

Java言語の特徴（OS非依存・JVM・バイトコード）と、`javac`によるコンパイルから`java`コマンドでの実行までの基本手順を学ぶ単元です。さらにクラスブロック・`main()`メソッド・コメント・リテラル（アンダースコア規則含む）・識別子と予約語・基本データ型8種とオブジェクト参照型の違い・各種演算子（前置/後置インクリメント、優先順位）・`String`および`StringBuilder`クラスの主要メソッドまでを網羅します。

## 📝 要点サマリー

- JavaはソースコードをJavaバイトコード（.class）にコンパイルし、各OSのJVMが解釈実行するためOSに依存しない
- 実行手順は「.java作成 → javac ソースファイル名.java → .class生成 → java クラス名（拡張子不要）」
- main()メソッドは `public static void main(String[] args)`（または `String args[]`）で記述する必要がある
- 識別子は英数字・`_`・`$`が使え、数字先頭不可・予約語（Java 9から`_`単体も含む）と `true/false/null` は不可。ただし `var` 等は識別子として使用可能
- 基本データ型は8種類（byte/short/int/long/float/double/char/boolean）。longは末尾L、floatは末尾Fを付ける
- 数値リテラルのアンダースコア `_` は先頭・末尾・小数点やL/Fの前後・`0x`/`0b`の前後途中は不可だが、8進数 `0` の直後は可
- Stringはオブジェクト参照型であり、再代入は上書きではなく参照先の変更になる。文字列自体の編集にはStringBuilderを使う
- 後置（`num++`）は式評価後に加算、前置（`++num`）は加算後に式評価。文字列比較には `==` ではなく `equals()` を使う

## 💻 重要コマンド・コード例

**ページ6（第2章 Java基礎 — プログラム作成）**

```
javac ソースファイル名.java
```

**ページ7（第2章 Java基礎 — コンパイル）**

```
cd C:\ocjp
```

**ページ7（第2章 Java基礎 — コンパイル）**

```
javac Sample2_1.java
```

**ページ9（第2章 Java基礎 — プログラムの実行）**

```
java クラス名
```

**ページ9（第2章 Java基礎 — プログラムの実行）**

```
java Sample2_1
```

**ページ10（第2章 Java基礎 — プログラムの構造）**

```
public class Sample2_1 {
    public static void main(String[] args) {
        System.out.println("Hello!!");
    }
}
```

**ページ12（第2章 Java基礎 — クラスブロック）**

```
[修飾子] class クラス名 { …… }
```

**ページ12（第2章 Java基礎 — クラスブロック）**

```
public static void main(String[] args) {
    ・・・実行する処理・・・
}
```

**ページ13（第2章 Java基礎 — メソッドブロック）**

```
public static void main(String args[]) { }
```

**ページ13（第2章 Java基礎 — メソッドブロック）**

```
public static void main(String[] args) { }
```

**ページ13（第2章 Java基礎 — メソッドブロック）**

```
System.out.println("出力したいデータ"); // 出力後改行する
```

**ページ13（第2章 Java基礎 — メソッドブロック）**

```
System.out.print("出力したいデータ"); // 出力後改行しない
```

**ページ15（第2章 Java基礎 — 戻り値）**

```
public static void main(String[] args){}
```

**ページ16（第2章 Java基礎 — コメント）**

```
/* ①ここはコメントです。
   複数行でもかまいません。 */
/**
 * ②Javadocコマンド。HTML化できる形式です。
 */
class Sample2_1 {
    // ③この行はコメント
    public static void main(String[] args) {
        System.out.println("Hello!!"); // ③ここから後ろだけコメント
    }
}
```

**ページ18（第2章 Java基礎 — リテラル）**

```
public class Sample2_2 {
    public static void main(String[] args) {
        System.out.println(255);        // 10進数
        System.out.println(0b11111111); // 2進数
        System.out.println(0377);       // 8進数
        System.out.println(0xff);       // 16進数
        System.out.println(3e4);        // 指数
        System.out.println('A');        // 1文字
        System.out.println('\u3012');   // Unicode
        System.out.println("Hello");    // 文字列
        System.out.println(true);       // 論理値
    }
}
```

**ページ22（第2章 Java基礎 — 変数）**

```
int num;
```

**ページ23（第2章 Java基礎 — 変数）**

```
num = 10;
```

**ページ23（第2章 Java基礎 — 変数）**

```
int num = 10;
```

**ページ24（第2章 Java基礎 — 変数）**

```
public class Sample2_3 {
    public static void main(String[] args) {
        int a; // 変数の宣言
        a = 100; // 値の代入
        int b = 300; // 変数の宣言と代入
        System.out.println(a);
        System.out.println(b);
        a = 200; // 値の代入
        System.out.println(a);
    }
}
```

**ページ27（第2章 Java基礎 — 基本データ型）**

```
public class Sample2_4 {
    public static void main(String[] args) {
        int i = 100;
        byte b = 10;
        short s = 20;
        long l = 30L;
        float f = 1.15F;
        double d = 2.25;
        char c = 'A';
        boolean bo = true;
        System.out.println("int     : " + i);
        System.out.println("byte    : " + b);
        System.out.println("short   : " + s);
        System.out.println("long    : " + l);
        System.out.println("float   : " + f);
        System.out.println("double  : " + d);
        System.out.println("char    : " + c);
        System.out.println("boolean : " + bo);
    }
}
```

**ページ29（第2章 Java基礎 — 基本データ型（アンダースコア数値リテラル））**

```
int a = 123_456_789; // OK
int b = 1_2___3;     // OK（_の使用回数に制限はない）
int c = _123;        // NG（先頭・末尾は不可）
double d = 123_.456; // NG（小数点の前後不可）
long e = 12345_L;    // NG（Lの直前不可）
float f = 123.45_F;  // NG（Fの直前不可）
int g = 0_b10110;    // NG（0bの前後・途中不可）
int h = 0_7610;      // OK（8進数0の直後は可）
int i = 0x_12AF;     // NG（0xの前後・途中不可）
```

**ページ30（第2章 Java基礎 — オブジェクト参照型（文字列））**

```
String str1 = "ライオン";
String str2 = "ライオン";
```

**ページ31（第2章 Java基礎 — オブジェクト参照型（文字列））**

```
String str1 = "ライオン";
str1 = "ペンギン";
```

**ページ32（第2章 Java基礎 — オブジェクト参照型（文字列））**

```
public class Sample2_5 {
    public static void main(String args[]) {
        char c1 = 'H'; char c2 = 'e'; char c3 = 'l'; char c4 = 'l'; char c5 = 'o';
        String str = "Hello";
        System.out.println("char型   : " + c1 + c2 + c3 + c4 + c5);
        System.out.println("String型 : " + str);
    }
}
```

**ページ33（第2章 Java基礎 — オブジェクト参照型（文字列））**

```
public class Sample2_6 {
    public static void main(String args[]) {
        String str1 = "ライオン";
        String str2 = "ペンギン";
        System.out.println("str1 : " + str1);
        System.out.println("str2 : " + str2);
        str2 = str1;
        System.out.println("str2 = str1; を行いました。");
        System.out.println("str1 : " + str1);
        System.out.println("str2 : " + str2);
        str1 = "ゾウ";
        System.out.println("str1の文字列を変更しました。");
        System.out.println("str1 : " + str1);
        System.out.println("str2 : " + str2);
    }
}
```

**ページ37（第2章 Java基礎 — 算術演算子）**

```
public class Sample2_7 {
    public static void main(String[] args) {
        int a = 10;
        int b = 2;
        System.out.println("a + b = " + (a + b));
        System.out.println("a - b = " + (a - b));
        System.out.println("a * b = " + (a * b));
        System.out.println("a / b = " + (a / b));
        System.out.println("a % b = " + (a % b));
        System.out.println("-a    = " + (-a));
    }
}
```

**ページ38（第2章 Java基礎 — インクリメントとデクリメント）**

```
public class Sample2_8 {
    public static void main(String args[]) {
        int num;
        System.out.println("後置の場合");
        num = 10;
        System.out.println(num++);
        System.out.println(num);
        System.out.println("前置の場合");
        num = 10;
        System.out.println(++num);
        System.out.println(num);
    }
}
```

**ページ42（第2章 Java基礎 — 関係演算子）**

```
public class Sample2_9 {
    public static void main(String args[]) {
        int a = 10;
        int b = 20;
        System.out.println("a == b : " + (a == b));
        System.out.println("a != b : " + (a != b));
        System.out.println("a > b  : " + (a > b));
        System.out.println("a >= b : " + (a >= b));
        System.out.println("a < b  : " + (a < b));
        System.out.println("a <= b : " + (a <= b));
    }
}
```

**ページ43（第2章 Java基礎 — Stringクラス）**

```
char charAt(int i)
```

**ページ43（第2章 Java基礎 — Stringクラス）**

```
int indexOf(String str)
```

**ページ43（第2章 Java基礎 — Stringクラス）**

```
int length()
```

**ページ43（第2章 Java基礎 — Stringクラス）**

```
String toString()
```

**ページ44（第2章 Java基礎 — Stringクラス）**

```
public class Sample2_10 {
    public static void main(String[] args) {
        String str = "きつね";
        System.out.println(str.charAt(0));
        System.out.println(str.charAt(1));
        System.out.println(str.charAt(2));
        System.out.println(str.indexOf("つ"));
        System.out.println("何文字？>>>> " + str.length());
        System.out.println(str.toString());
    }
}
```

**ページ46（第2章 Java基礎 — 文字列（StringBuilderクラス））**

```
public class Sample2_11 {
    public static void main(String[] args) {
        StringBuilder sb = new StringBuilder();
        System.out.println(sb.append("きつね"));
        System.out.println(sb.insert(0, "きた"));
        System.out.println(sb.reverse());
        System.out.println(sb.delete(3, 5));
        System.out.println(sb.replace(1, 2, "ま"));
        System.out.println(sb.substring(0, 2));
        System.out.println(sb.substring(0));
    }
}
```

## 📖 重要用語の解説

| 用語 | 意味・解説 |
|---|---|
| JVM（Java仮想マシン） / JRE / JDK | JVMはJavaバイトコードを各OS上で実行する仮想マシン。JREは実行環境（JVM+クラスライブラリ）、JDKはコンパイラ等を含む開発キット。 |
| javac / java コマンド | `javac ファイル名.java` でソースをコンパイルして.classを生成し、`java クラス名`（拡張子なし）で実行する。 |
| main()メソッド | Javaプログラム実行時に最初に呼び出される特別なメソッド。`public static void main(String[] args)` の形式で記述する。 |
| リテラル | ソースコード内に直接記述する固定値。整数（2/8/10/16進数）・浮動小数点・文字・文字列・論理値・nullの6種類がある。 |
| 識別子 / キーワード（予約語） | 識別子は変数・メソッド・クラス名。予約語（Java 9から `_` 単体含む）や `true/false/null` は使えないが、`var` 等は使用可能。 |
| 基本データ型（プリミティブ型） | Javaの8種類の基本型：byte(8bit), short(16bit), int(32bit), long(64bit), float(32bit), double(64bit), char(16bit), boolean(1bit)。 |
| オブジェクト参照型（リファレンス型） | 配列・列挙・クラス（Stringなど）・インタフェースなど基本データ型以外のすべて。値そのものではなく参照先を保持する。 |
| 前置・後置インクリメント（++x / x++） | 変数を1増やす演算子。前置（++x）は1足した後に式を評価し、後置（x++）は式を評価した後に1足す。 |
| instanceof | `x instanceof y` の形で、xがyと同じクラスまたはサブクラスの場合にtrueを返す関係演算子。 |
| String クラス | 文字列を表す不変の参照型クラス。`charAt()`, `indexOf()`, `length()`, `toString()` などのメソッドを持つ。 |
| StringBuilder クラス | 文字列の追加・挿入・削除・置換が可能な可変文字列クラス。`append()`, `insert()`, `reverse()`, `delete()`, `replace()`, `substring()` 等を持つ。 |

## ✍️ 自分のメモ

> ここに分からなかった点・覚えたいことを書く
