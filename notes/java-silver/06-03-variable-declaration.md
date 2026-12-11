# 📘 Java Silver 対策講座 / 6-3. 変数宣言 勉強ノート

> [📄 完全テキスト](../../text/java-silver/06-03-variable-declaration.md) ｜ [📝 確認問題](../../quiz/java-silver-quiz.md) ｜ [第4回まとめ](../by-lesson/lesson-04.md)

## ✅ 学習成果チェックリスト（シラバス）

- [ ] インスタンス変数とstatic変数の違いについて説明できること。
- [ ] クラスおよびメソッドの定義方法を説明できること。
- [ ] 引数および戻り値について説明できること。

## 📌 単元要約

Javaにおける3種類の変数（インスタンス変数、static変数／クラス変数、ローカル変数）の違いと初期化ルールを学ぶ単元です。インスタンス変数は各オブジェクトが個別に持ち、static変数はクラス全体で1つを共有する仕組みを `Dog` クラスのサンプルで理解します。また、デフォルト値による自動初期化の有無（ローカル変数は初期化必須）も押さえます。

## 📝 要点サマリー

- インスタンス変数（フィールド）は各オブジェクトが個別に持ち、`参照変数名.インスタンス変数名` でアクセスする
- static変数（クラス変数）はクラスに1つだけ存在し、全オブジェクトで共有され、`クラス名.static変数名` でインスタンス化せずに使える
- ローカル変数はメソッドの引数やメソッド内で定義され、メソッド終了時に解放される
- インスタンス変数とstatic変数は未初期化でもデフォルト値（数値0、booleanはfalse、charは\u0000、参照型はnull）が自動設定される
- ローカル変数は自動初期化されないため、初期化せずに使用するとコンパイルエラーになる

## 💻 重要コマンド・コード例

**ページ2（第5章 クラス定義 変数宣言）**

```
public class Sample5_1 {
    int x = 20; // xはインスタンス変数です

    static int y = 35; // yはstatic変数です

    void method(int z) { // zはローカル変数です
        int i = 99; // iはローカル変数です。
    }
}
```

**ページ3（第5章 クラス定義 変数宣言）**

```
public class Sample5_2 {
    public static void main(String[] args) {

        Dog dog1 = new Dog("メロン", "柴犬");
        Dog dog2 = new Dog("ポチ", "ミニチュアダックス");
        Dog dog3 = new Dog("まさお", "ラブラドール・レトリーバー");

        System.out.println("名前は" + dog1.getName() + "で、犬種は" + dog1.getKensyu() + "です。");
        System.out.println("名前は" + dog2.getName() + "で、犬種は" + dog2.getKensyu() + "です。");
        System.out.println("名前は" + dog3.getName() + "で、犬種は" + dog3.getKensyu() + "です。");

        // static変数はインスタンス化しなくても良い
        System.out.println("数 : " + Dog.count + "匹です。");
    }
}

class Dog {
    static int count;
```

**ページ4（第5章 クラス定義 変数宣言）**

```
String name;
    String kensyu;

    public Dog(String n, String k) {
        name = n;
        kensyu = k;
        count++;
    }
    String getName() {
        return name;
    }
    String getKensyu() {
        return kensyu;
    }
}
```

**ページ5（第5章 クラス定義 変数宣言）**

```
public Dog(String n, String k) {
    name = n;
    kensyu = k;
    count++;
}
```

**ページ6（第5章 クラス定義 変数宣言）**

```
class Dog {
    static int count; // static変数
    String name;      // インスタンス変数
    String kensyu;    // インスタンス変数
```

## 📖 重要用語の解説

| 用語 | 意味・解説 |
|---|---|
| インスタンス変数（フィールド） | クラスブロック直下に定義され、インスタンス化された各オブジェクトが個別に保持する変数。 |
| static変数（クラス変数） | static修飾子を付けてクラス直下に定義される変数。クラス全体で1つだけ存在し全インスタンスで共有される。 |
| ローカル変数 | メソッドの引数やメソッド内で宣言される変数。自動初期化されないため使用前の初期化が必須。 |
| デフォルト値 | 明示的に初期化されないインスタンス変数・static変数に自動設定される初期値（intは0、booleanはfalse、参照型はnull等）。 |

## ✍️ 自分のメモ

> ここに分からなかった点・覚えたいことを書く
