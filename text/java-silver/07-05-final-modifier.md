# Java Silver 対策講座 / 7-5. final修飾子

- **教科書**: Java Silver 対策講座
- **シラバス区分**: JavaSilver対策講座
- **対応回次**: 第7回
- **ページ数**: 3 ページ
- **取得日時**: 2026-12-10T07:17:05.374Z
- **URL**: https://app.bookns.jp/
- **学習リンク**: [📘 単元勉強ノート](../../notes/java-silver/07-05-final-modifier.md) ｜ [📝 確認問題](../../quiz/java-silver-quiz.md)

## 📌 単元の概要

`final`修飾子をクラス・変数・メソッドにそれぞれ適用したときの意味の違いを学びます。クラスでは継承禁止、変数では定数化（再代入不可）、メソッドではオーバーライド禁止となり、インスタンス変数とローカル変数の初期化ルールの違いもサンプルコードで確認します。

---

## 7-5. final修飾子

### ページ 1：第6章 継承、ポリモフィズム - final修飾子

■final修飾子
final修飾子はクラス、メソッド、変数に適用することができます。
ただし、それぞれによって具体的な意味は少しずつ異なります。

●クラスに使用：
クラスにfinalを使用した場合、クラスを拡張できなくなる（継承禁止）。
[アクセス修飾子] final class クラス名{ }

●変数に使用：
変数にfinalを使用した場合、変数の値は定数となり、変更できなくなる。

●メソッドに使用：
メソッドにfinalを使用した場合、オーバーライドできなくなる。
つまり、finalメソッドは、オーバーライドさせないと宣言したメソッドとなる。
[アクセス修飾子] final 戻り値の型 メソッド名(引数){ }

```
[アクセス修飾子] final class クラス名{ }
```

```
[アクセス修飾子] final 戻り値の型 メソッド名(引数){ }
```

### ページ 2：第6章 継承、ポリモフィズム - final変数の例（Sample6_5.java）

final変数の例（Sample6_5.java 1〜17行目）

```
class FinTest {
    final int a = 15; // final指定のインスタンス変数です
    static final int b = 25; // final指定のstatic変数です
    static int c = 35; // static変数です（変更可能）
    int d = 45; // インスタンス変数です
    int e; // インスタンス変数です（デフォルト値で初期化）

    void method() {
        int f; // ローカル変数（初期化されてません）
        System.out.println("a  " + a);
        System.out.println("b  " + b);
        System.out.println("c  " + c);
        System.out.println("d  " + d);
        System.out.println("e  " + e);
        // System.out.println("f   " +f); //初期化されてないのでコンパイルエラー
    }
}
```

### ページ 3：第6章 継承、ポリモフィズム - final変数の例（実行結果）

Sample6_5.java（18〜26行目）と実行結果

○ Sample6_5.javaの実行結果
a  15
b  25
c  50
d  45
e  0

```
public class Sample6_5 {
    public static void main(String[] args) {
        // FinTest.b=50;//b はfinalなので変更不可です
        FinTest.c = 50; // c は変更可能

        FinTest f = new FinTest();
        f.method();
    }
}
```

