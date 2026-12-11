# 📘 Java Silver 対策講座 / 6-5. メソッドの呼び出し 勉強ノート

> [📄 完全テキスト](../../text/java-silver/06-05-method-invocation.md) ｜ [📝 確認問題](../../quiz/java-silver-quiz.md) ｜ [第4回まとめ](../by-lesson/lesson-04.md)

## ✅ 学習成果チェックリスト（シラバス）

- [ ] インスタンス変数とstatic変数の違いについて説明できること。
- [ ] クラスおよびメソッドの定義方法を説明できること。
- [ ] 引数および戻り値について説明できること。

## 📌 単元要約

インスタンスメソッドとstaticメソッドの呼び出し方と制約を学ぶ単元です。インスタンスメソッドは `参照変数名.メソッド名()` で呼び出し、staticメソッドは `クラス名.メソッド名()` に加えて `参照変数名.staticメソッド名()` でも呼び出せることを確認します。また、staticメソッドから同クラス内の非staticメソッドを直接呼び出すとコンパイルエラーになる重要ルールを習得します。

## 📝 要点サマリー

- インスタンスメソッドは `参照変数名.メソッド名()` で呼び出す（`クラス名.メソッド名()` は不可）
- staticメソッドは `クラス名.メソッド名()` で呼び出すのが基本だが、`参照変数名.staticメソッド名()` でも呼び出せる
- staticメソッドから自身のクラス内の非staticメソッドを直接呼び出すとコンパイルエラーになる
- メソッドの引数は0個以上指定でき、複数ある場合はカンマ区切りで `引数型 引数名` を並べる

## 💻 重要コマンド・コード例

**ページ1（第5章 クラス定義 メソッドの呼び出し）**

```
class Teacher {
    String name;

    void setName(String x) {
        name = x;
    }

    String getName() {
        return name;
    }
}

class Sample5_3 {
    public static void main(String[] args) {
```

**ページ2（第5章 クラス定義 メソッドの呼び出し）**

```
// 佐藤さんオブジェクトをインスタンス化しメソッドを呼び出し名前を代入
        Teacher s1 = new Teacher();
        s1.setName("佐藤さん");

        // 田中さんオブジェクトをインスタンス化しメソッドを呼び出し名前を代入
        Teacher s2 = new Teacher();
        s2.setName("田中さん");

        // 名前を表示
        System.out.println("名前：" + s1.getName());
        System.out.println("名前：" + s2.getName());
    }
}
```

**ページ3（第5章 クラス定義 メソッドの呼び出し）**

```
class Human {
    static void show(){ //staticメソッド
        System.out.println("staticメソッド");
        show2(); //staticでないメソッドを呼んでいますが、これはコンパイルエラーになります。
    }
    void show2(){
        System.out.println("非staticメソッド");
    }
}
```

**ページ4（第5章 クラス定義 メソッドの呼び出し）**

```
class MetTest {
    static void metTest1() { // staticメソッドの定義です
        System.out.println("staticメソッドが呼ばれました。");
    }
    void metTest2() { // インスタンスメソッドの定義です
        System.out.println("インスタンスメソッドが呼ばれました。");
    }
}

public class Sample5_4 {
    public static void main(String[] args) {
        MetTest.metTest1(); // クラス名.Staticメソッド名
        // MetTest.metTest2(); //staticメソッドでないので不可
        System.out.println();
```

**ページ5（第5章 クラス定義 メソッドの呼び出し）**

```
MetTest mt = new MetTest(); // インスタンス化
        mt.metTest1(); // staticメソッドはこの呼び出しでも可
        mt.metTest2(); // 参照変数名.メソッド名
    }
}
```

## 📖 重要用語の解説

| 用語 | 意味・解説 |
|---|---|
| 参照変数名.メソッド名() | インスタンス化されたオブジェクトのメソッド（インスタンスメソッド）を呼び出す基本構文。 |
| クラス名.メソッド名() | インスタンス化せずにstaticメソッド（クラスメソッド）を呼び出す基本構文。 |
| staticメソッドの制約 | staticメソッド内から同クラス内の非staticメソッドを直接呼び出すとコンパイルエラーになるルール。 |

## ✍️ 自分のメモ

> ここに分からなかった点・覚えたいことを書く
