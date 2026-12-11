# 📘 Java Silver 対策講座 / 7-16. Java API 勉強ノート

> [📄 完全テキスト](../../text/java-silver/07-16-java-api.md) ｜ [📝 確認問題](../../quiz/java-silver-quiz.md) ｜ [第8回まとめ](../by-lesson/lesson-08.md)

## ✅ 学習成果チェックリスト（シラバス）

- [ ] インタフェースの特徴を説明できること。
- [ ] 基本データ型およびオブジェクト参照型の型変換を把握すること。

## 📌 単元要約

Java APIはJavaが提供する標準ライブラリです。すべてのクラスのルートである java.lang.Object クラス（equals, getClass, hashCode, toString）と、文字列比較における ==（参照先比較）と equals()（文字列内容比較）の違い、インスタンス化不要で使える java.lang.Math クラス（PI, E, max, min, random, abs, pow）、さらに System.arraycopy() などの配列関連メソッドを学びます。

## 📝 要点サマリー

- Java APIはJava言語が提供する標準ライブラリで、機能を部品化して提供している
- すべてのクラスは extends を書かなくても暗黙的に java.lang.Object クラスを継承している
- Stringの比較では、== は参照先（オブジェクトの同一性）を比較し、.equals() は文字列の内容を比較する
- java.lang.Math クラスの定数（PI, E）やメソッド（max, min, random, abs, pow）はすべて static でインスタンス化不要
- Math.random() は 0.0以上 1.0未満の double 値を返す
- 配列関連メソッドとして System.arraycopy()、Class.isArray()、ArrayList.toArray() がある

## 💻 重要コマンド・コード例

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

## 📖 重要用語の解説

| 用語 | 意味・解説 |
|---|---|
| Java API | Java言語が標準で提供するライブラリ群。 |
| java.lang.Object | Javaのクラス階層の最上位（ルート）に位置するクラス。すべてのクラスが暗黙的に継承する。 |
| equals(Object obj) | オブジェクト同士を比較するメソッド。Stringクラスでは文字列の内容が等しいかを比較する。 |
| java.lang.Math | 定数（PI, E）や数学計算メソッド（max, min, random, abs, pow）をすべてstaticで提供するクラス。 |
| System.arraycopy() | コピー元配列の指定位置からコピー先配列の指定位置へ指定要素数をコピーするstaticメソッド。 |
| Class.isArray() / ArrayList.toArray() | isArray()は配列かどうかを判定し、toArray()はArrayListの要素を配列（Object[]）に変換して返す。 |

## ✍️ 自分のメモ

> ここに分からなかった点・覚えたいことを書く
