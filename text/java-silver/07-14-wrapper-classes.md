# Java Silver 対策講座 / 7-14. ラッパークラス

- **教科書**: Java Silver 対策講座
- **シラバス区分**: JavaSilver対策講座
- **対応回次**: 第8回
- **ページ数**: 1 ページ
- **取得日時**: 2026-12-10T07:20:41.100Z
- **URL**: https://app.bookns.jp/
- **学習リンク**: [📘 単元勉強ノート](../../notes/java-silver/07-14-wrapper-classes.md) ｜ [📝 確認問題](../../quiz/java-silver-quiz.md)

## 📌 単元の概要

ラッパークラスは基本データ型（int, double, booleanなど）に対応するオブジェクト参照型のクラス（Integer, Double, Booleanなど）です。String型の文字列を数値などの基本データ型へ変換する際は「ラッパークラス.parseXXX(String s)」を使用します（ただしchar型は対象外）。

---

## 7-14. ラッパークラス

### ページ 1：ラッパークラスと基本データ型への変換

■ラッパークラス
オブジェクト参照型から基本データ型にキャストすることもできます。その場合、ラッパークラスを使用します。
例えば、コマンドライン引数から数字を入力し、それを計算し結果を表示するプログラムを作成しようとした場合、コマンドライン引数からは、String型で入力されます。そのままでは、計算することができません。そのため、数値に変換します。以下の構文で変換します。

基本データ型 変数 = ラッパークラス.parseXXX(String s);

ラッパークラスは表6-2のとおりです。
構文のラッパークラス部分は、変換したい基本データ型に対応させ、parseXXXのXXX部分には基本データ型が入ります。
double型に変換するのであれば、DoubleクラスからparseDoubleメソッドを呼び出し変換します。

[表6-2 文字列型のキャスト（元の基本データ型とラッパークラス）]
・byte → Byte(byte value) , Byte(String s)
・short → Short(short value) , Short(String s)
・char → Character(char value)
・int → Integer(int value) , Integer(String s)
・long → Long(long value) , Long(String s)
・float → Float(float value) , Float(String s)
・double → Double(double value) , Double(String s)
・boolean → Boolean(boolean value) , Boolean(String s)

型変換する際に、変換するデータ型のデータ領域を超えてしまう場合はコンパイルエラーになるため注意が必要です。
char型はこの構文ではないので気をつけましょう

```
基本データ型 変数 = ラッパークラス.parseXXX(String s);
```

