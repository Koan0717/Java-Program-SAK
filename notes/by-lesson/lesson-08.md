# 📗 第8回：[Java Silver] 継承、ポリモフィズム2 まとめノート

> [📚 総合目次](../../README.md) ｜ [📝 第8回 確認問題](../../quiz/by-lesson/lesson-08-quiz.md)

## ✅ この回の学習成果チェックリスト

- [ ] インタフェースの特徴を説明できること。
- [ ] 基本データ型およびオブジェクト参照型の型変換を把握すること。

## 📘 Java Silver 対策講座 / 7-9. インタフェース

> [📄 完全テキスト](../../text/java-silver/07-09-interface.md) ｜ [📘 単元別ノート](../java-silver/07-09-interface.md)

### 📌 単元要約

インタフェースは公開する操作の仕様を定義する仕組みで、interfaceキーワードで宣言し、implementsでクラスに実装（複数実装可）します。変数は暗黙的にpublic static final（定数）、メソッドは暗黙的にpublic abstractとなり、実装クラスでは必ずpublicを付けてすべてオーバーライドします。また、インタフェース同士はextendsで複数継承でき、Java SE 8以降はデフォルトメソッドとstaticメソッドも定義できます。

### 📝 要点サマリー

- インタフェースは公開されている操作の仕様をまとめたもので、インスタンス化できない
- インタフェース内の変数は暗黙的に public static final が付与される定数であり、宣言時の初期化が必須
- インタフェース内の抽象メソッドは暗黙的に public abstract が付与される
- 実装クラスは implements キーワードで複数実装でき、すべての抽象メソッドを必ず public でオーバーライドする必要がある
- インタフェース同士は extends キーワードで複数継承できる（例: interface C extends A, B {}）
- Java SE 8以降、デフォルトメソッド（default、publicのみ・Objectのequals/hashCode/toStringは不可）とstaticメソッド（public/privateのみ・protected不可）が定義できる

### 💻 重要コマンド・コード例

**ページ2（インタフェースの宣言と変数（定数））**

```
interface MyInterface { // インタフェース
    int a; // 初期化していないためコンパイルエラーになります。
    int b = 10; // b〜fはコンパイルできます。
    public int c = 20;
    static int d = 30;
    final int e = 40;
    public static final int f = 50;
}
```

**ページ3（インタフェースのメソッドと実装（implements））**

```
class クラス名 implements インタフェース名1, インタフェース名2 {}
```

**ページ4（インタフェースの継承）**

```
interface C extends A, B { }
```

**ページ5（インタフェースの使用例（Sample6_11.java 前半））**

```
interface MyInterface { // スーパーインタフェース
    int a = 10;
    public void getComment();
}
interface SubInterface extends MyInterface { // サブインタフェース
    int getSum();
}
// サブインタフェースを実装するとスーパーインタフェースも実装される
class C implements SubInterface {
    public void getComment() {
        System.out.println("スーパーインタフェースを実装する");
    }
    public int getSum() {
        return (a + 5);
    }
}
```

**ページ6（インタフェースの使用例（Sample6_11.java 後半・実行結果））**

```
public class Sample6_11 {
    public static void main(String[] args) {
        C c1 = new C();
        c1.getComment(); // スーパーインタフェース実装
        System.out.println(c1.getSum()); // サブインタフェース実装
    }
}
```

**ページ7（インタフェースの追加仕様（Java SE 8以降））**

```
default void method() { }
```

### 📖 重要用語の解説

| 用語 | 意味・解説 |
|---|---|
| interface | 操作の仕様を定義するインタフェースを宣言するためのキーワード。 |
| implements | クラスがインタフェースを実装する際に使うキーワード。カンマ区切りで複数指定できる。 |
| 実装クラス | インタフェースをimplementsで実装するクラス。具象クラスの場合はすべての抽象メソッドをpublicでオーバーライドする。 |
| デフォルトメソッド (default) | Java SE 8からインタフェースに定義できるようになった処理本体を持つ具象メソッド。修飾子はpublicのみ。 |
| インタフェースのstaticメソッド | Java SE 8からインタフェースに定義できるstaticメソッド。アクセス修飾子はpublicとprivateのみ指定可能（protectedは不可）。 |

### ✍️ 自分のメモ

> ここに分からなかった点・覚えたいことを書く

## 📘 Java Silver 対策講座 / 7-10. 型変換

> [📄 完全テキスト](../../text/java-silver/07-10-type-conversion.md) ｜ [📘 単元別ノート](../java-silver/07-10-type-conversion.md)

### 📌 単元要約

Javaの基本データ型とオブジェクト参照型には「暗黙的な型変換」と「明示的な型変換（キャスト）」の2種類があります。基本データ型では格納領域が広い方へは暗黙的に変換され、狭い方へはキャストが必要です。オブジェクト参照型では継承関係・実装関係にある型同士のみ型変換できます。

### 📝 要点サマリー

- 型変換には「暗黙的な型変換」と「明示的な型変換（キャスト）」の2種類がある
- 基本データ型の暗黙的な型変換は、byte → short/char → int → long → float → double のように格納領域が広い方へ行われる
- 基本データ型のキャストは、格納領域が狭い方へ強制的に型変換する際に行う
- オブジェクト参照型の型変換は、継承関係または実装関係にあるもののみ可能

### 💻 重要コマンド・コード例

（コード例なし）

### 📖 重要用語の解説

| 用語 | 意味・解説 |
|---|---|
| 暗黙的な型変換 | Java実行環境が自動で行う安全な型変換。基本データ型では格納領域が広い型への変換が該当する。 |
| 明示的な型変換（キャスト） | 開発者が型を指定して強制的に行う型変換。基本データ型では格納領域が狭い型への変換などで行う。 |

### ✍️ 自分のメモ

> ここに分からなかった点・覚えたいことを書く

## 📘 Java Silver 対策講座 / 7-11. 基本データ型の型変換

> [📄 完全テキスト](../../text/java-silver/07-11-primitive-type-conversion.md) ｜ [📘 単元別ノート](../java-silver/07-11-primitive-type-conversion.md)

### 📌 単元要約

基本データ型の暗黙的な型変換は「拡大変換のルール」に従い、より広い型（例: int→double）へ自動変換されます（booleanは変換不可）。一方、広い型から狭い型へ変換するにはキャスト演算子「(変換したい型) 変数」を使いますが、double→intのように小数点以下が切り捨てられたりデータがあふれたりする点に注意が必要です。

### 📝 要点サマリー

- 基本データ型の暗黙的な型変換は拡大変換のルールで行われる（例: char→int/long/float/double、int→long/float/double）
- boolean型は他の基本データ型へ暗黙的な型変換ができない
- 格納領域の広い型から狭い型への暗黙的変換はコンパイルエラーになる
- キャスト演算子は「(変換したい型) 変換元の変数」と記述する
- floatやdoubleからintへキャストすると小数点以下は切り捨てられる（データあふれに注意）

### 💻 重要コマンド・コード例

**ページ2（基本データ型の型変換の使用例（Sample6_12.java））**

```
class Sample6_12 {
    public static void main(String[] args) {
        int i = 5;
        double d = 2.5;

        System.out.print("int → double : ");
        double id = i;
        System.out.println(id);

        System.out.print("double → char : ");
        // char dc = d; 暗黙的変換では不可能なためコンパイルエラーとなる。
        // System.out.println(dc);
    }
}
```

**ページ3（基本データ型のキャスト）**

```
(変換したい型) 変換元の変数;
```

**ページ4（基本データ型のキャスト使用例（Sample6_13.java））**

```
class Sample6_13 {
    public static void main(String[] args) {
        int i = 10;
        double d = 2.5;

        short shortInt = (short) i;
        System.out.println("int → short : " + shortInt);

        int intDouble = (int) d;
        System.out.println("double → int : " + intDouble);
    }
}
```

### 📖 重要用語の解説

| 用語 | 意味・解説 |
|---|---|
| 拡大変換 | 基本データ型において、格納領域が狭い型からより広い型へ暗黙的に変換するルール。 |
| キャスト演算子 ((型) 値) | 明示的に型変換を行うための演算子。格納領域の狭い型への変換を可能にする。 |

### ✍️ 自分のメモ

> ここに分からなかった点・覚えたいことを書く

## 📘 Java Silver 対策講座 / 7-12. オブジェクト参照型の型変換

> [📄 完全テキスト](../../text/java-silver/07-12-reference-type-conversion.md) ｜ [📘 単元別ノート](../java-silver/07-12-reference-type-conversion.md)

### 📌 単元要約

オブジェクト参照型の暗黙的な型変換（アップキャスト）は、サブクラスからスーパークラス、または実装クラスからインタフェースの方向で行われます。代入時やメソッドの引数渡しで利用でき、オーバーライドされたメソッドはサブクラス側が優先して呼ばれますが、スーパークラスやインタフェースに定義されていない独自メソッドは呼び出せません。

### 📝 要点サマリー

- 参照型の型変換には、変数型とオブジェクト間に継承関係または実現（実装）関係が必要
- サブクラス→スーパークラス、実装クラス→インタフェースへの変換は暗黙的に行われる
- 暗黙的型変換後の変数からは、スーパークラス／インタフェースにないサブクラス独自メソッドは呼び出せない
- メソッドがオーバーライドされている場合は、サブクラス側のメソッドが優先して呼び出される

### 💻 重要コマンド・コード例

**ページ1（オブジェクト参照型の型変換（継承関係））**

```
class superclass{ method(引数){} }
class subclass extends superclass{}
superclass sub = new subclass();
method(new subclass()); // void method(superclass superI){}
```

**ページ2（オブジェクト参照型の型変換（実装関係））**

```
interface インタフェース1 {}
class 実装クラス implements インタフェース1 {}
インタフェース1 w1 = new 実装クラス();
Met(new 実装クラス()); // void Met(インタフェース1 W1) {}
```

**ページ3（参照型の暗黙的型変換の使用例（Sample6_14.java））**

```
abstract class School {
    String name;
    public abstract void getName();
    public void setName(String n) {
        name = n;
    }
}
class Students extends School {
    public void getName() {
        System.out.println("名前 ： " + name);
    }
}

public class Sample6_14 {
    public static void main(String[] args) {
        School s1 = new Students();
        s1.setName("山田");
        s1.getName();
    }
}
```

### 📖 重要用語の解説

| 用語 | 意味・解説 |
|---|---|
| 参照型の暗黙的な型変換 | サブクラスのインスタンスをスーパークラス型変数へ、実装クラスのインスタンスをインタフェース型変数へ自動変換すること。 |
| 実現関係（実装関係） | クラスが implements でインタフェースを実装している関係。 |

### ✍️ 自分のメモ

> ここに分からなかった点・覚えたいことを書く

## 📘 Java Silver 対策講座 / 7-13. オブジェクト参照型のキャスト

> [📄 完全テキスト](../../text/java-silver/07-13-reference-type-casting.md) ｜ [📘 単元別ノート](../java-silver/07-13-reference-type-casting.md)

### 📌 単元要約

スーパークラス型やインタフェース型の変数からサブクラス／実装クラス独自のメソッドを呼び出すには、参照型のキャスト（ダウンキャスト）が必要です。「(変換したい型) 変換元の変数」と明示的にキャストすることで、実装クラス側で定義されたすべてのメソッドを利用できるようになります。

### 📝 要点サマリー

- スーパークラス型／インタフェース型変数では、サブクラス／実装クラス独自のメソッドを直接呼び出せない
- 参照型のキャストは「(変換したい型) 変換元の変数」と記述する
- 例：BlueSchool bs1 = (BlueSchool) s1; とキャストすることで、BlueSchool独自の ensoku() を呼び出せるようになる

### 💻 重要コマンド・コード例

**ページ1（オブジェクト参照型のキャストと使用例（Sample6_15.java 前半））**

```
interface Subject {
    public void japanese();
    public void history();
}
class BlueSchool implements Subject {
    public void japanese() {
        System.out.println("国語の授業");
    }
    public void history() {
        System.out.println("日本史の授業");
    }
    public void ensoku() {
        System.out.println("遠足");
    }
}
```

**ページ2（オブジェクト参照型のキャスト使用例（Sample6_15.java 後半・実行結果））**

```
class Sample6_15 {
    public static void main(String[] args) {
        Subject s1 = new BlueSchool();
        s1.japanese();
        s1.history();
        // キャストします
        BlueSchool bs1 = (BlueSchool) s1;
        bs1.ensoku();
    }
}
```

### 📖 重要用語の解説

| 用語 | 意味・解説 |
|---|---|
| 参照型のキャスト | スーパークラス型やインタフェース型の変数を、サブクラス型や実装クラス型へ明示的に型変換すること。 |

### ✍️ 自分のメモ

> ここに分からなかった点・覚えたいことを書く

## 📘 Java Silver 対策講座 / 7-14. ラッパークラス

> [📄 完全テキスト](../../text/java-silver/07-14-wrapper-classes.md) ｜ [📘 単元別ノート](../java-silver/07-14-wrapper-classes.md)

### 📌 単元要約

ラッパークラスは基本データ型（int, double, booleanなど）に対応するオブジェクト参照型のクラス（Integer, Double, Booleanなど）です。String型の文字列を数値などの基本データ型へ変換する際は「ラッパークラス.parseXXX(String s)」を使用します（ただしchar型は対象外）。

### 📝 要点サマリー

- 基本データ型に対応するラッパークラス：Byte, Short, Character, Integer, Long, Float, Double, Boolean
- Stringから基本データ型への変換は「ラッパークラス.parseXXX(String s)」を使用する（例: Double.parseDouble(s)）
- char型は parseXXX 構文では変換できない（Characterクラス）

### 💻 重要コマンド・コード例

**ページ1（ラッパークラスと基本データ型への変換）**

```
基本データ型 変数 = ラッパークラス.parseXXX(String s);
```

### 📖 重要用語の解説

| 用語 | 意味・解説 |
|---|---|
| ラッパークラス | 8つの基本データ型をオブジェクトとして扱うためのクラス（Integer, Double, Character, Boolean など）。 |
| parseXXX(String s) | 文字列を対応する基本データ型へ変換するラッパークラスのstaticメソッド（例: Integer.parseInt, Double.parseDouble）。 |

### ✍️ 自分のメモ

> ここに分からなかった点・覚えたいことを書く

## 📘 Java Silver 対策講座 / 7-15. 文字列型のキャスト

> [📄 完全テキスト](../../text/java-silver/07-15-string-type-casting.md) ｜ [📘 単元別ノート](../java-silver/07-15-string-type-casting.md)

### 📌 単元要約

コマンドライン引数などで受け取った String 型の数字をそのまま「+」で足すと文字列連結（"10" + "20" → "1020"）になります。数値として加算するには Integer.parseInt() などを使って int 型へ変換する必要があります。

### 📝 要点サマリー

- コマンドライン引数（String[] args）は String 型として受け取られる
- String 型同士を + でつなぐと数値の加算ではなく文字列の連結になる
- Integer.parseInt(str) を使うことで String 型を int 型に変換して数値計算できる

### 💻 重要コマンド・コード例

**ページ1（文字列型のキャスト使用例（Sample6_16.java））**

```
class Sample6_16 {
    public static void main(String[] args) {
        String str1 = args[0];
        String str2 = args[1];

        int num1 = Integer.parseInt(str1);
        int num2 = Integer.parseInt(str2);

        // str1 + str2 をすると
        System.out.println("str1 + str2 : " + str1 + str2);
        // int型に型変換すると
        System.out.println("合計 ： " + (num1 + num2));
    }
}
```

### 📖 重要用語の解説

| 用語 | 意味・解説 |
|---|---|
| Integer.parseInt(String s) | 数字を表す String 型の文字列を基本データ型の int 型へ変換するメソッド。 |

### ✍️ 自分のメモ

> ここに分からなかった点・覚えたいことを書く

## 📘 Java Silver 対策講座 / 7-16. Java API

> [📄 完全テキスト](../../text/java-silver/07-16-java-api.md) ｜ [📘 単元別ノート](../java-silver/07-16-java-api.md)

### 📌 単元要約

Java APIはJavaが提供する標準ライブラリです。すべてのクラスのルートである java.lang.Object クラス（equals, getClass, hashCode, toString）と、文字列比較における ==（参照先比較）と equals()（文字列内容比較）の違い、インスタンス化不要で使える java.lang.Math クラス（PI, E, max, min, random, abs, pow）、さらに System.arraycopy() などの配列関連メソッドを学びます。

### 📝 要点サマリー

- Java APIはJava言語が提供する標準ライブラリで、機能を部品化して提供している
- すべてのクラスは extends を書かなくても暗黙的に java.lang.Object クラスを継承している
- Stringの比較では、== は参照先（オブジェクトの同一性）を比較し、.equals() は文字列の内容を比較する
- java.lang.Math クラスの定数（PI, E）やメソッド（max, min, random, abs, pow）はすべて static でインスタンス化不要
- Math.random() は 0.0以上 1.0未満の double 値を返す
- 配列関連メソッドとして System.arraycopy()、Class.isArray()、ArrayList.toArray() がある

### 💻 重要コマンド・コード例

**ページ2（Objectクラスの主なメソッドとequals()使用例（前半））**

```
public class Sample6_17 {
    public static void main(String[] args) {
        String str1 = "こんにちは";
        String str2 = "こんにちは";

        System.out.println("str1 == str2");
        if (str1 == str2) {
```

**ページ3（equals()メソッド使用例（Sample6_17.java 中盤））**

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

**ページ4（equals()メソッド使用例（Sample6_17.java 後半・実行結果））**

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

**ページ5（== と equals() の違いの解説）**

```
String obj1 = new String("こんにちは");
String obj2 = new String("こんにちは");
```

**ページ7（Mathクラス使用例（Sample6_18.java））**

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

**ページ8（配列に関係するメソッド）**

```
System.arraycopy(Object src, int srcPos, Object dest, int destPos, int length)
```

### 📖 重要用語の解説

| 用語 | 意味・解説 |
|---|---|
| Java API | Java言語が標準で提供するライブラリ群。 |
| java.lang.Object | Javaのクラス階層の最上位（ルート）に位置するクラス。すべてのクラスが暗黙的に継承する。 |
| equals(Object obj) | オブジェクト同士を比較するメソッド。Stringクラスでは文字列の内容が等しいかを比較する。 |
| java.lang.Math | 定数（PI, E）や数学計算メソッド（max, min, random, abs, pow）をすべてstaticで提供するクラス。 |
| System.arraycopy() | コピー元配列の指定位置からコピー先配列の指定位置へ指定要素数をコピーするstaticメソッド。 |
| Class.isArray() / ArrayList.toArray() | isArray()は配列かどうかを判定し、toArray()はArrayListの要素を配列（Object[]）に変換して返す。 |

### ✍️ 自分のメモ

> ここに分からなかった点・覚えたいことを書く

## 📘 Java Silver 対策講座 / 7-17. まとめ

> [📄 完全テキスト](../../text/java-silver/07-17-summary.md) ｜ [📘 単元別ノート](../java-silver/07-17-summary.md)

### 📌 単元要約

継承・ポリモフィズム章の総まとめです。継承（スーパークラス／サブクラス）、オーバーロードとオーバーライドの違い、final修飾子、superとthis、抽象クラスとインタフェース、キャスト（明示的な型変換）、Java APIといった主要用語の定義を整理します。

### 📝 要点サマリー

- 継承は既存クラス（スーパークラス）のメンバを新しいクラス（サブクラス）へ受け継ぐ仕組み
- オーバーロードは同一クラス内で引数の型・数が異なるメソッドを複数定義すること、オーバーライドはスーパークラスのメソッドをサブクラスで再定義すること
- 抽象クラス（abstractクラス）は抽象メソッドを持てるクラス、インタフェースは公開されている操作をまとめた仕様
- キャストは明示的な型変換、Java APIはJava言語が提供する標準ライブラリ

### 💻 重要コマンド・コード例

（コード例なし）

### 📖 重要用語の解説

| 用語 | 意味・解説 |
|---|---|
| オーバーロード | 同じクラス内で引数の型や数が異なる同名メソッドを複数定義すること。 |
| オーバーライド | スーパークラスのインスタンスメソッドをサブクラスで再定義すること。 |
| 抽象クラス (abstractクラス) | 処理内容を記述しない抽象メソッドを持つことができるクラス。 |

### ✍️ 自分のメモ

> ここに分からなかった点・覚えたいことを書く
