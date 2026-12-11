# 📘 Java Silver 対策講座 / 7-2. クラスの継承 勉強ノート

> [📄 完全テキスト](../../text/java-silver/07-02-class-inheritance.md) ｜ [📝 確認問題](../../quiz/java-silver-quiz.md) ｜ [第7回まとめ](../by-lesson/lesson-07.md)

## ✅ 学習成果チェックリスト（シラバス）

- [ ] 継承およびオーバーライドの方法を理解できること。
- [ ] 抽象クラスを説明できること。

## 📌 単元要約

既存のクラス（スーパークラス）のメンバを新しいクラス（サブクラス）が引き継ぐ「継承」の仕組みと、`extends`キーワードによる構文を学びます。Javaでは多重継承が禁止されていること、`final`クラスは継承できないこと、さらにサブクラスのインスタンス化時にスーパークラスの引数なしコンストラクタが自動的に先に呼ばれる動作を確認します。

## 📝 要点サマリー

- 継承は `class サブクラス名 extends スーパークラス名 {}` で宣言する。
- Javaでは複数クラスを同時に継承する「多重継承」はできないが、多段継承（継承したクラスをさらに継承）は可能。
- `final`キーワードが付いたクラスは継承（サブクラス作成）ができない。
- サブクラスをインスタンス化すると、まずスーパークラスの引数なしコンストラクタが自動的に呼び出される。

## 💻 重要コマンド・コード例

**ページ1（第6章 継承、ポリモフィズム - クラスの継承）**

```
class 犬 extends 動物 { }
```

**ページ2（第6章 継承、ポリモフィズム - クラスの継承）**

```
class Staff{
  String name;
  void getName(){...}
}

class Manager extends Staff{
  int salary;
  void getSalary(){...}
}
```

**ページ3（第6章 継承、ポリモフィズム - クラスの継承（Sample6_1.java））**

```
class Animal { // スーパークラス
    private String voice;
    private String name;

    public Animal() { // コンストラクタ
        System.out.println("動物を登録しました。");
    }
    public void setAnimal(String n, String v) {
        name = n;
        voice = v;
    }
    public void showAnimal() {
        System.out.println("名前は" + name + "で" + voice + "と鳴きます。");
    }
}
class Dogs extends Animal { // サブクラス
    Dogs() {
        System.out.println("犬が登録されました。");
    }
}
```

**ページ4（第6章 継承、ポリモフィズム - クラスの継承（実行結果））**

```
public class Sample6_1 {
    public static void main(String[] args) {
        Dogs d1 = new Dogs(); // サブクラスをインスタンス化
        d1.setAnimal("クッキー", "わんわん");
        d1.showAnimal();
    }
}
```

## 📖 重要用語の解説

| 用語 | 意味・解説 |
|---|---|
| スーパークラス（親クラス） | 継承元となる既存のクラス。共通の属性や操作を定義する。 |
| サブクラス（子クラス） | スーパークラスを継承し、独自の属性や操作を追加・拡張するクラス。 |
| extends | クラスの継承を宣言するためのJavaキーワード。 |
| 多重継承 | 1つのクラスが複数のクラスを同時に継承すること。Javaではクラスの多重継承は禁止されている。 |

## ✍️ 自分のメモ

> ここに分からなかった点・覚えたいことを書く
