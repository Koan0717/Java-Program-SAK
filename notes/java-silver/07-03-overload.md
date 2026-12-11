# 📘 Java Silver 対策講座 / 7-3. オーバーロード 勉強ノート

> [📄 完全テキスト](../../text/java-silver/07-03-overload.md) ｜ [📝 確認問題](../../quiz/java-silver-quiz.md) ｜ [第7回まとめ](../by-lesson/lesson-07.md)

## ✅ 学習成果チェックリスト（シラバス）

- [ ] 継承およびオーバーライドの方法を理解できること。
- [ ] 抽象クラスを説明できること。

## 📌 単元要約

1つのクラス内で引数の型や数が異なる同名メソッドを複数定義する「オーバーロード」の仕組みを学びます。呼び出し時の引数に応じて適切なメソッドが自動選択されること、戻り値の型だけが異なる定義はコンパイルエラーになること、さらにコンストラクタでも同様にオーバーロードできることを確認します。

## 📝 要点サマリー

- オーバーロードは、1つのクラス内で「引数の型または数（並び順）」が異なる同名メソッドを複数定義する仕組み。
- メソッド名と引数の型・数が同じで、戻り値の型だけが異なる場合はコンパイルエラーとなる。
- コンストラクタもメソッドと同様に、引数の数や型を変えてオーバーロードできる。

## 💻 重要コマンド・コード例

**ページ1（第6章 継承、ポリモフィズム - オーバーロード）**

```
class Human {
    private String name = "名無し";
    private int age = 0;

    public void setData() { // 引数なし
    }
    public void setData(String n) { // 引数1つ
        name = n;
    }
    public void setData(String n, int a) { // 引数2つ
        name = n;
        age = a;
    }
    public void showData() {
        System.out.println("名前は" + name + "さんです。年齢は" + age + "歳です。");
```

**ページ2（第6章 継承、ポリモフィズム - オーバーロード（実行結果））**

```
}
}

public class Sample6_2 {
    public static void main(String[] args) {
        Human h1 = new Human(); // 引数なし
        h1.setData();
        h1.showData();
        h1.setData("高橋");
        h1.showData();
        h1.setData("鈴木", 25);
        h1.showData();
    }
}
```

**ページ3（第6章 継承、ポリモフィズム - コンストラクタのオーバーロード）**

```
class Car3 {
    private String color = "決まっていません";
    private int number = 0;

    public Car3() {
    }
    public Car3(String c) {
        color = c;
    }
    public Car3(String c, int n) {
        color = c;
        number = n;
    }
    public void show() {
        System.out.println("色は[" + color + "]でナンバーは[" + number + "]です。");
    }
}
```

**ページ4（第6章 継承、ポリモフィズム - コンストラクタのオーバーロード（実行結果））**

```
public class Sample6_3 {
    public static void main(String[] args) {
        Car3 car1 = new Car3();
        Car3 car2 = new Car3("red");
        Car3 car3 = new Car3("green", 1234);

        car1.show();
        car2.show();
        car3.show();
    }
}
```

## 📖 重要用語の解説

| 用語 | 意味・解説 |
|---|---|
| オーバーロード | 1つのクラス内で引数の型や数が異なる同一名のメソッドを複数定義すること。 |
| コンストラクタのオーバーロード | 引数の数やデータ型が異なる複数のコンストラクタを定義し、インスタンス生成時の初期化方法を選べるようにすること。 |

## ✍️ 自分のメモ

> ここに分からなかった点・覚えたいことを書く
