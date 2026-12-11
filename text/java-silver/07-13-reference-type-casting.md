# Java Silver 対策講座 / 7-13. オブジェクト参照型のキャスト

- **教科書**: Java Silver 対策講座
- **シラバス区分**: JavaSilver対策講座
- **対応回次**: 第8回
- **ページ数**: 3 ページ
- **取得日時**: 2026-12-10T07:20:26.661Z
- **URL**: https://app.bookns.jp/
- **学習リンク**: [📘 単元勉強ノート](../../notes/java-silver/07-13-reference-type-casting.md) ｜ [📝 確認問題](../../quiz/java-silver-quiz.md)

## 📌 単元の概要

スーパークラス型やインタフェース型の変数からサブクラス／実装クラス独自のメソッドを呼び出すには、参照型のキャスト（ダウンキャスト）が必要です。「(変換したい型) 変換元の変数」と明示的にキャストすることで、実装クラス側で定義されたすべてのメソッドを利用できるようになります。

---

## 7-13. オブジェクト参照型のキャスト

### ページ 1：オブジェクト参照型のキャストと使用例（Sample6_15.java 前半）

■オブジェクト参照型のキャスト
暗黙的な型変換では、スーパークラスからオーバーライドしたメソッドは呼び出せましたが、サブクラス側で独自に定義したメソッドを呼び出せませんでした。これを意図的に型変換するには、参照型のキャストを行う必要があります。
参照型のキャストを行う構文は、以下の通りとなります。

(変換したい型) 変換元の変数;

参照型キャスト使用例(Sample6_15.java)
Subject インタフェースを実装した BlueSchool クラスに、独自メソッド ensoku() を定義した例。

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

### ページ 2：オブジェクト参照型のキャスト使用例（Sample6_15.java 後半・実行結果）

Subject 型の変数 s1 に BlueSchool インスタンスを代入した後、(BlueSchool) s1 とキャストして変数 bs1 に代入し、BlueSchool 独自の ensoku() メソッドを呼び出している。

○ Sample6_15.javaの実行結果
国語の授業
日本史の授業
遠足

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

### ページ 3：オブジェクト参照型のキャストの仕組み解説

■オブジェクト参照型のキャスト
Sample6_4.javaの解説をします。（※Sample6_15.javaの解説）
18行目で Subject型のs1という変数を定義し、BlueSchoolというクラスをインタフェースを実装する実装クラスとして生成しました。
そのため、s1はSubjectインタフェース内のメソッドを参照しており利用することができます。

[図解] Subject型変数 s1 は、BlueSchool インスタンス内の「国語メソッド」「日本史メソッド」（Subjectインタフェースに定義あり）は参照できるが、BlueSchool 独自の「遠足メソッド」には×印がついて参照できない構造図。

遠足メソッドは、BlueSchoolクラスの独自メソッドのためs1の参照先には含まれていません。
このメソッドを実装するには、22行目のように、キャストを行います。
キャストされた変数bs1には、BlueSchoolクラスで定義されているメソッドのすべてを実装することができるようになります。

