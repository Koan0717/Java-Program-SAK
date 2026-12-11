# 📘 Java Silver 対策講座 / 7-5. final修飾子 勉強ノート

> [📄 完全テキスト](../../text/java-silver/07-05-final-modifier.md) ｜ [📝 確認問題](../../quiz/java-silver-quiz.md) ｜ [第7回まとめ](../by-lesson/lesson-07.md)

## ✅ 学習成果チェックリスト（シラバス）

- [ ] 継承およびオーバーライドの方法を理解できること。
- [ ] 抽象クラスを説明できること。

## 📌 単元要約

`final`修飾子をクラス・変数・メソッドにそれぞれ適用したときの意味の違いを学びます。クラスでは継承禁止、変数では定数化（再代入不可）、メソッドではオーバーライド禁止となり、インスタンス変数とローカル変数の初期化ルールの違いもサンプルコードで確認します。

## 📝 要点サマリー

- クラスに `final` を付けると継承禁止（サブクラス作成不可）になる。
- 変数に `final` を付けると定数となり、後から値を変更できない。
- メソッドに `final` を付けるとオーバーライド禁止になる。
- インスタンス変数はデフォルト値（intなら0）で初期化されるが、ローカル変数は未初期化のまま参照するとコンパイルエラーになる。

## 💻 重要コマンド・コード例

**ページ1（第6章 継承、ポリモフィズム - final修飾子）**

```
[アクセス修飾子] final class クラス名{ }
```

**ページ1（第6章 継承、ポリモフィズム - final修飾子）**

```
[アクセス修飾子] final 戻り値の型 メソッド名(引数){ }
```

**ページ2（第6章 継承、ポリモフィズム - final変数の例（Sample6_5.java））**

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

**ページ3（第6章 継承、ポリモフィズム - final変数の例（実行結果））**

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

## 📖 重要用語の解説

| 用語 | 意味・解説 |
|---|---|
| finalクラス | `final`修飾子が付いたクラス。他のクラスから継承することができない。 |
| final変数 | `final`修飾子が付いた変数。定数となり、一度代入した値を変更できない。 |
| finalメソッド | `final`修飾子が付いたメソッド。サブクラスでオーバーライドすることができない。 |

## ✍️ 自分のメモ

> ここに分からなかった点・覚えたいことを書く
