# Java Silver 対策講座 / 7-3. オーバーロード

- **教科書**: Java Silver 対策講座
- **シラバス区分**: JavaSilver対策講座
- **対応回次**: 第7回
- **ページ数**: 4 ページ
- **取得日時**: 2026-12-10T07:16:23.046Z
- **URL**: https://app.bookns.jp/
- **学習リンク**: [📘 単元勉強ノート](../../notes/java-silver/07-03-overload.md) ｜ [📝 確認問題](../../quiz/java-silver-quiz.md)

## 📌 単元の概要

1つのクラス内で引数の型や数が異なる同名メソッドを複数定義する「オーバーロード」の仕組みを学びます。呼び出し時の引数に応じて適切なメソッドが自動選択されること、戻り値の型だけが異なる定義はコンパイルエラーになること、さらにコンストラクタでも同様にオーバーロードできることを確認します。

---

## 7-3. オーバーロード

### ページ 1：第6章 継承、ポリモフィズム - オーバーロード

■オーバーロード
オーバーロードとは1つのクラス内で引数の型、数が異なる同一名のメソッドを複数定義することをいいます。
メソッドをオーバーロードすることにより、メソッドを呼び出したときに指定した引数の型や数に応じて、それに対応するメソッドが呼び出されます。
ですが、メソッド名や引数の型や数が同じでも、戻り値の型が違うとコンパイルエラーとなります。

オーバーロード（Sample6_2.java 1〜15行目）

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

### ページ 2：第6章 継承、ポリモフィズム - オーバーロード（実行結果）

Sample6_2.java（16〜29行目）と実行結果

○ Sample6_2.javaの実行結果
名前は名無しさんです。年齢は0歳です。
名前は高橋さんです。年齢は0歳です。
名前は鈴木さんです。年齢は25歳です。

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

### ページ 3：第6章 継承、ポリモフィズム - コンストラクタのオーバーロード

■コンストラクタのオーバーロード
コンストラクタでも扱うことができます。メソッド同様、引数の数やデータ型によって用意することができます。

コンストラクタのオーバーロード（Sample6_3.java 1〜17行目）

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

### ページ 4：第6章 継承、ポリモフィズム - コンストラクタのオーバーロード（実行結果）

Sample6_3.java（18〜28行目）と実行結果

○ Sample6_3.javaの実行結果
色は[決まっていません]でナンバーは[0]です。
色は[red]でナンバーは[0]です。
色は[green]でナンバーは[1234]です。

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

