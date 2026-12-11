# Java Silver 対策講座 / 6-8. コンストラクタ

- **教科書**: Java Silver 対策講座
- **シラバス区分**: JavaSilver対策講座
- **対応回次**: 第6回
- **ページ数**: 4 ページ
- **取得日時**: 2026-12-10T07:11:34.955Z
- **URL**: https://app.bookns.jp/
- **学習リンク**: [📘 単元勉強ノート](../../notes/java-silver/06-08-constructors.md) ｜ [📝 確認問題](../../quiz/java-silver-quiz.md)

## 📌 単元の概要

クラスのインスタンス化と同時に自動呼び出しされ、オブジェクトの初期化を行う「コンストラクタ」の定義と使い方を学ぶ単元です。クラス名と同名・戻り値の型なし（voidも不要）・オーバーロード可能というルールと、引数付きコンストラクタでインスタンス生成と初期化を簡潔に書く例（`Trainer`, `Car2`）を確認します。

---

## 6-8. コンストラクタ

### ページ 1：第5章 クラス定義 コンストラクタ

○ コンストラクタ
コンストラクタとは、クラスをインスタンス化する際に必ず呼び出されるブロックで、オブジェクトの初期化を行います。
初期化は、インスタンス化と同時に行われる処理となります。
コンストラクタの構文は、以下の通りとなります。

【修飾子】 コンストラクタ名 (引数の型1 引数名1, 引数の型2 引数名2, ...) {
    コンストラクタ内の処理
}

コンストラクタ名は、クラス名と同じでなくてはなりません。
また、特殊なメソッドで、戻り値がなくvoidも必要ありません。
ですが、通常のメソッドと同じようにオーバーロードすることが可能です。（オーバーロードの説明は第6章で行います）

コンストラクタ(Sample5_7.java)
[図解] `Trainer` クラス内にインスタンス変数 `String name;` と、クラス名と同じ名前で戻り値の型が定義されていないコンストラクタ `Trainer()` およびオーバーロードされた `Trainer(String n)` が定義されている。

```
【修飾子】 コンストラクタ名 (引数の型1 引数名1, 引数の型2 引数名2, ...) {
    コンストラクタ内の処理
}
```

```
class Trainer {
    String name;
    Trainer() { // コンストラクタの定義
        name = "名無し";
    }
    Trainer(String n) { // コンストラクタのオーバーロード
        name = n;
    }
}
```

### ページ 2：第5章 クラス定義 コンストラクタ

Sample5_7.java（続き）

○ Sample5_7.javaの実行結果
名前：名無し
名前：田中さん

```
class Sample5_7 {
    public static void main(String[] args) {

        // 名無しオブジェクトをインスタンス化
        Trainer s1 = new Trainer();

        // 田中さんオブジェクトをインスタンス化
        Trainer s2 = new Trainer("田中さん");

        // 名前を表示
        System.out.println("名前：" + s1.name);
        System.out.println("名前：" + s2.name);
    }
}
```

### ページ 3：第5章 クラス定義 コンストラクタ

インスタンス化の説明で作成したサンプルプログラムでもコンストラクタを用いて簡略化することができます。

コンストラクタの例 2 (Sample5_8.java)

```
class Car2 {
    String color;
    int num;
    double gas;
    public Car2(String c, int n, double g) {
        color = c;
        num = n;
        gas = g;
    }

    public void show() {
        System.out.println("車の色は " + color + " ナンバーは [" + num + "] 燃料は [" + gas
            + "] ");
    }
}
```

### ページ 4：第5章 クラス定義 コンストラクタ

Sample5_8.java（続き）

○ Sample5_8.javaの実行結果
車の色は red ナンバーは [100] 燃料は [20.5]
車の色は blue ナンバーは [200] 燃料は [30.5]
車の色は green ナンバーは [300] 燃料は [40.5]

```
public class Sample5_8 {
    public static void main(String[] args) {
        Car2 [] cars = {new Car2("red", 100, 20.5),
                        new Car2("blue", 200, 30.5),
                        new Car2("green", 300, 40.5)};

        for(Car2 car : cars){
            car.show();
        }
    }
}
```

