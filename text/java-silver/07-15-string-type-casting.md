# Java Silver 対策講座 / 7-15. 文字列型のキャスト

- **教科書**: Java Silver 対策講座
- **シラバス区分**: JavaSilver対策講座
- **対応回次**: 第8回
- **ページ数**: 1 ページ
- **取得日時**: 2026-12-10T07:20:55.146Z
- **URL**: https://app.bookns.jp/
- **学習リンク**: [📘 単元勉強ノート](../../notes/java-silver/07-15-string-type-casting.md) ｜ [📝 確認問題](../../quiz/java-silver-quiz.md)

## 📌 単元の概要

コマンドライン引数などで受け取った String 型の数字をそのまま「+」で足すと文字列連結（"10" + "20" → "1020"）になります。数値として加算するには Integer.parseInt() などを使って int 型へ変換する必要があります。

---

## 7-15. 文字列型のキャスト

### ページ 1：文字列型のキャスト使用例（Sample6_16.java）

文字列型のキャスト使用例(Sample6_16.java)
コマンドライン引数（args[0], args[1]）で「10」「20」を受け取り、Stringのまま「+」で連結した場合（"1020"）と、Integer.parseInt() で int 型に変換してから加算した場合（30）の違いを確認する例。

コマンドライン引数で「10」「20」と入力します。

○Sample6_16.javaの実行結果
str1 + str2 : 1020
合計 ： 30

```
class Sample6_16 {
    public static void main(String[] args) {
        String str1 = args[0];
        String str2 = args[1];

        int num1 = Integer.parseInt(str1);
        int num2 = Integer.parseInt(str2);

        // str1 + str2 をすると
        System.out.println("str1 + str2 : " + str1 + str2);
        // int型に型変換すると
        System.out.println("合計 ： " + (num1 + num2));
    }
}
```

