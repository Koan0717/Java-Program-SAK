# 📘 Java Silver 対策講座 / 7-14. ラッパークラス 勉強ノート

> [📄 完全テキスト](../../text/java-silver/07-14-wrapper-classes.md) ｜ [📝 確認問題](../../quiz/java-silver-quiz.md) ｜ [第8回まとめ](../by-lesson/lesson-08.md)

## ✅ 学習成果チェックリスト（シラバス）

- [ ] インタフェースの特徴を説明できること。
- [ ] 基本データ型およびオブジェクト参照型の型変換を把握すること。

## 📌 単元要約

ラッパークラスは基本データ型（int, double, booleanなど）に対応するオブジェクト参照型のクラス（Integer, Double, Booleanなど）です。String型の文字列を数値などの基本データ型へ変換する際は「ラッパークラス.parseXXX(String s)」を使用します（ただしchar型は対象外）。

## 📝 要点サマリー

- 基本データ型に対応するラッパークラス：Byte, Short, Character, Integer, Long, Float, Double, Boolean
- Stringから基本データ型への変換は「ラッパークラス.parseXXX(String s)」を使用する（例: Double.parseDouble(s)）
- char型は parseXXX 構文では変換できない（Characterクラス）

## 💻 重要コマンド・コード例

**ページ1（ラッパークラスと基本データ型への変換）**

```
基本データ型 変数 = ラッパークラス.parseXXX(String s);
```

## 📖 重要用語の解説

| 用語 | 意味・解説 |
|---|---|
| ラッパークラス | 8つの基本データ型をオブジェクトとして扱うためのクラス（Integer, Double, Character, Boolean など）。 |
| parseXXX(String s) | 文字列を対応する基本データ型へ変換するラッパークラスのstaticメソッド（例: Integer.parseInt, Double.parseDouble）。 |

## ✍️ 自分のメモ

> ここに分からなかった点・覚えたいことを書く
