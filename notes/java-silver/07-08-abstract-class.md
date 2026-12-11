# 📘 Java Silver 対策講座 / 7-8. 抽象クラス 勉強ノート

> [📄 完全テキスト](../../text/java-silver/07-08-abstract-class.md) ｜ [📝 確認問題](../../quiz/java-silver-quiz.md) ｜ [第7回まとめ](../by-lesson/lesson-07.md)

## ✅ 学習成果チェックリスト（シラバス）

- [ ] 継承およびオーバーライドの方法を理解できること。
- [ ] 抽象クラスを説明できること。

## 📌 単元要約

処理内容を持たない「抽象メソッド」を含むことができる「抽象クラス（`abstract class`）」の構文と役割を学びます。抽象クラス自体は直接インスタンス化できず、継承したサブクラスですべての抽象メソッドをオーバーライドして実装する必要があること、また共通処理やコンストラクタは抽象クラス側に持たせられることを確認します。

## 📝 要点サマリー

- 抽象クラスは `abstract class クラス名`、抽象メソッドは `abstract 戻り値型 メソッド名();`（`{}` は書かず `;` で終了）と記述する。
- `class abstract クラス名` の語順や、抽象メソッドに `{}` を書くことはコンパイルエラーになる。
- 抽象クラス自身は `new` で直接インスタンス化できないが、コンストラクタを持つことはできる。
- 抽象クラスを `extends` で継承した具象サブクラスは、すべての抽象メソッドをオーバーライドして実装する必要がある。
- 共通部分を抽象クラスにまとめ、サブクラスごとに異なる処理だけを独自実装させる設計に役立つ。

## 💻 重要コマンド・コード例

**ページ1（第6章 継承、ポリモフィズム - 抽象クラス）**

```
abstract class クラス名 {
    abstract 戻り値の型 メソッド名(引数の型1 引数名1, ...);
    戻り値の型 メソッド名(引数の型1 引数名1, ...) {}
}
```

**ページ2（第6章 継承、ポリモフィズム - 抽象クラスの継承と実装）**

```
abstract class A { // abstractクラス宣言
    String str = "aaa";
    public abstract void show(); // abstractメソッド
}
class B extends A { // サブクラス
    public void show() { // オーバーライド
        System.out.println(str);
    }
}
```

**ページ4（第6章 継承、ポリモフィズム - 抽象クラスの使用例（Sample6_10.java））**

```
abstract class Car { // 抽象クラス
    Car() { // コンストラクタは使用できます。
        System.out.println("自動車を作成します");
    }
    abstract public String setLight(); // 抽象メソッド
}
class CarA extends Car { // 抽象クラスを継承したサブクラス(A社)
    CarA() {
        System.out.println("A社のパーツを使います。");
    }
    public String setLight() { // オーバーライド
        return "丸ライト";
    }
}
class CarB extends Car { // 抽象クラスを継承したサブクラス(B社)
    CarB() {
        System.out.println("B社のパーツを使います。");
    }
    public String setLight() { // オーバーライド
        return "四角ライト";
    }
}
```

**ページ5（第6章 継承、ポリモフィズム - 抽象クラスの使用例（実行結果））**

```
class Sample6_10 {
    public static void main(String[] args) {
        Car a1 = new CarA(); // インスタンス化できるのはサブクラス
        System.out.println("ライトは" + a1.setLight() + "を取り付けました");

        System.out.println(); // 改行

        Car b1 = new CarB();
        System.out.println("ライトは" + b1.setLight() + "を取り付けました");
    }
}
```

## 📖 重要用語の解説

| 用語 | 意味・解説 |
|---|---|
| 抽象クラス（abstractクラス） | `abstract`キーワードを付けて宣言する、直接インスタンス化できないクラス。共通機能と抽象メソッドを定義する。 |
| 抽象メソッド（abstractメソッド） | 処理内容（`{}`）を持たずセミコロンで終わるメソッド。サブクラスでのオーバーライドを強制する。 |
| 具象クラス | 抽象クラスとは対照的に、すべての処理が実装されており直接インスタンス化できる通常のクラス。 |

## ✍️ 自分のメモ

> ここに分からなかった点・覚えたいことを書く
