# 📘 Java Silver 対策講座 / 7-15. 文字列型のキャスト 勉強ノート

> [📄 完全テキスト](../../text/java-silver/07-15-string-type-casting.md) ｜ [📝 確認問題](../../quiz/java-silver-quiz.md) ｜ [第8回まとめ](../by-lesson/lesson-08.md)

## ✅ 学習成果チェックリスト（シラバス）

- [ ] インタフェースの特徴を説明できること。
- [ ] 基本データ型およびオブジェクト参照型の型変換を把握すること。

## 📌 単元要約

コマンドライン引数などで受け取った String 型の数字をそのまま「+」で足すと文字列連結（"10" + "20" → "1020"）になります。数値として加算するには Integer.parseInt() などを使って int 型へ変換する必要があります。

## 📝 要点サマリー

- コマンドライン引数（String[] args）は String 型として受け取られる
- String 型同士を + でつなぐと数値の加算ではなく文字列の連結になる
- Integer.parseInt(str) を使うことで String 型を int 型に変換して数値計算できる

## 💻 重要コマンド・コード例

**ページ1（文字列型のキャスト使用例（Sample6_16.java））**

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

## 📖 重要用語の解説

| 用語 | 意味・解説 |
|---|---|
| Integer.parseInt(String s) | 数字を表す String 型の文字列を基本データ型の int 型へ変換するメソッド。 |

## ✍️ 自分のメモ

> ここに分からなかった点・覚えたいことを書く
