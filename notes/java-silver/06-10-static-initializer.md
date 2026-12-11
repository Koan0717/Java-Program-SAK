# 📘 Java Silver 対策講座 / 6-10. staticイニシャライザ 勉強ノート

> [📄 完全テキスト](../../text/java-silver/06-10-static-initializer.md) ｜ [📝 確認問題](../../quiz/java-silver-quiz.md) ｜ [第6回まとめ](../by-lesson/lesson-06.md)

## ✅ 学習成果チェックリスト（シラバス）

- [ ] コンストラクタ、インスタンス化の説明ができること。
- [ ] パッケージとアクセス修飾子の関係を説明できること。
- [ ] ガベージコレクションについて説明できること。
- [ ] 必要なクラスをimportできること。

## 📌 単元要約

クラスが初めて参照されたときに一度だけ実行される「staticイニシャライザ（静的初期化）」の構文と実行タイミングを学ぶ単元です。複数回インスタンス化しても `static { ... }` ブロックは最初の1回しか実行されないことを `TestClass` のサンプルで確認します。

## 📝 要点サマリー

- staticイニシャライザ（静的初期化）は `static { 処理; }` の形式で定義する
- クラスが初めて参照されたときに一度だけ呼び出される
- クラスの初期化前や `main()` メソッドの呼び出し前に行いたい初期化処理に使う
- 同じクラスを複数回 `new` しても、staticイニシャライザは最初の1回しか実行されない

## 💻 重要コマンド・コード例

**ページ1（第5章 クラス定義 staticイニシャライザ）**

```
static データ型 変数;
static {
    処理;
}
```

**ページ1（第5章 クラス定義 staticイニシャライザ）**

```
class TestClass {
    static int count = 0;
    static {
        count++;
        System.out.println("count : " + count);
    }
    int num;
    public TestClass(int i) {
        num = i;
    }
```

**ページ2（第5章 クラス定義 staticイニシャライザ）**

```
void getNumber() {
        System.out.println(num);
    }
}

public class Sample5_9 {
    public static void main(String[] args) {
        TestClass[] tc1 = { new TestClass(10),
                            new TestClass(20),
                            new TestClass(30),
                            new TestClass(40), };
        for (TestClass tc2 : tc1) {
            tc2.getNumber();
        }
    }
}
```

## 📖 重要用語の解説

| 用語 | 意味・解説 |
|---|---|
| staticイニシャライザ（静的初期化） | `static { ... }` で定義され、そのクラスが初めて参照されたときに一度だけ自動実行される初期化ブロック。 |

## ✍️ 自分のメモ

> ここに分からなかった点・覚えたいことを書く
