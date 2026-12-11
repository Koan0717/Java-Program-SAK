# 📘 Java Silver 対策講座 / 7-13. オブジェクト参照型のキャスト 勉強ノート

> [📄 完全テキスト](../../text/java-silver/07-13-reference-type-casting.md) ｜ [📝 確認問題](../../quiz/java-silver-quiz.md) ｜ [第8回まとめ](../by-lesson/lesson-08.md)

## ✅ 学習成果チェックリスト（シラバス）

- [ ] インタフェースの特徴を説明できること。
- [ ] 基本データ型およびオブジェクト参照型の型変換を把握すること。

## 📌 単元要約

スーパークラス型やインタフェース型の変数からサブクラス／実装クラス独自のメソッドを呼び出すには、参照型のキャスト（ダウンキャスト）が必要です。「(変換したい型) 変換元の変数」と明示的にキャストすることで、実装クラス側で定義されたすべてのメソッドを利用できるようになります。

## 📝 要点サマリー

- スーパークラス型／インタフェース型変数では、サブクラス／実装クラス独自のメソッドを直接呼び出せない
- 参照型のキャストは「(変換したい型) 変換元の変数」と記述する
- 例：BlueSchool bs1 = (BlueSchool) s1; とキャストすることで、BlueSchool独自の ensoku() を呼び出せるようになる

## 💻 重要コマンド・コード例

**ページ1（オブジェクト参照型のキャストと使用例（Sample6_15.java 前半））**

```
interface Subject {
    public void japanese();
    public void history();
}
class BlueSchool implements Subject {
    public void japanese() {
        System.out.println("国語の授業");
    }
    public void history() {
        System.out.println("日本史の授業");
    }
    public void ensoku() {
        System.out.println("遠足");
    }
}
```

**ページ2（オブジェクト参照型のキャスト使用例（Sample6_15.java 後半・実行結果））**

```
class Sample6_15 {
    public static void main(String[] args) {
        Subject s1 = new BlueSchool();
        s1.japanese();
        s1.history();
        // キャストします
        BlueSchool bs1 = (BlueSchool) s1;
        bs1.ensoku();
    }
}
```

## 📖 重要用語の解説

| 用語 | 意味・解説 |
|---|---|
| 参照型のキャスト | スーパークラス型やインタフェース型の変数を、サブクラス型や実装クラス型へ明示的に型変換すること。 |

## ✍️ 自分のメモ

> ここに分からなかった点・覚えたいことを書く
