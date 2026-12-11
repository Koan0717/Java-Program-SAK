# Java Silver 対策講座 / 7-11. 基本データ型の型変換

- **教科書**: Java Silver 対策講座
- **シラバス区分**: JavaSilver対策講座
- **対応回次**: 第8回
- **ページ数**: 4 ページ
- **取得日時**: 2026-12-10T07:19:43.599Z
- **URL**: https://app.bookns.jp/
- **学習リンク**: [📘 単元勉強ノート](../../notes/java-silver/07-11-primitive-type-conversion.md) ｜ [📝 確認問題](../../quiz/java-silver-quiz.md)

## 📌 単元の概要

基本データ型の暗黙的な型変換は「拡大変換のルール」に従い、より広い型（例: int→double）へ自動変換されます（booleanは変換不可）。一方、広い型から狭い型へ変換するにはキャスト演算子「(変換したい型) 変数」を使いますが、double→intのように小数点以下が切り捨てられたりデータがあふれたりする点に注意が必要です。

---

## 7-11. 基本データ型の型変換

### ページ 1：基本データ型の型変換（拡大変換のルール）

■基本データ型の型変換
基本型の型変換は拡大変換のルールで行われます。Java実行環境がデータ格納領域がより広い型への変換を要求した時に、暗黙的な型変換が行われます。前のページの図6-1の通り図の上の型から下の型への変換は可能ですが、下から上への暗黙の変換はできずコンパイルエラーとなります。
どの型が何に変換可能かは、以下の表のとおりになっています。

[表6-1 暗黙的な型変換のルール]
・boolean → なし
・char → int, long, float, double
・byte → short, int, long, float, double
・short → int, long, float, double
・int → long, float, double
・long → float, double
・float → double
・double → なし

[図解] 小さな箱（int）から大きな箱（double）へ矢印が向かう図：「大きな箱に移し替えるようなイメージ」。

### ページ 2：基本データ型の型変換の使用例（Sample6_12.java）

基本データ型の型変換の使用例(Sample6_12.java)
int型をdouble型へ暗黙的に型変換する例。double型からchar型への暗黙的変換は不可能なためコンパイルエラーとなる（コメントアウトされている）。

○ Sample6_12.javaの実行結果
int → double : 5.0
double → char :

```
class Sample6_12 {
    public static void main(String[] args) {
        int i = 5;
        double d = 2.5;

        System.out.print("int → double : ");
        double id = i;
        System.out.println(id);

        System.out.print("double → char : ");
        // char dc = d; 暗黙的変換では不可能なためコンパイルエラーとなる。
        // System.out.println(dc);
    }
}
```

### ページ 3：基本データ型のキャスト

■基本データ型のキャスト
キャストは、明示的に型の変換を行います。暗黙的な型変換では、不可能だった変換が可能となります。
キャストの型変換（キャスト演算子）の構文は、以下の通りとなります。

(変換したい型) 変換元の変数;

暗黙的な型変換では、格納領域が大きい方へ型変換を行いました。つまり、キャストでは格納領域が大きい方から小さい方へ変換します。そのため、データによってはあふれてしまうことがあります。
例えば、float型の変数が2つあります。その答えをint型にキャストします。

[図解] 5.0 ÷ 2.0 の結果をint型の箱に入れると「2」が入り、小数部分の「0.5」が箱からあふれ出るイラスト。

答えは、「2.5」となるはずですが、「0.5」はint型には入りきらずあふれてしまい、表示されません。
このようなことがあるので注意しましょう。

```
(変換したい型) 変換元の変数;
```

### ページ 4：基本データ型のキャスト使用例（Sample6_13.java）

基本データ型のキャスト使用例(Sample6_13.java)
int型をshort型へ、double型をint型へ明示的にキャストする例。

○ Sample6_13.javaの実行結果
int → short : 10
double → int : 2

doubleからintに変換する場合は、小数点以下は表示されません。

```
class Sample6_13 {
    public static void main(String[] args) {
        int i = 10;
        double d = 2.5;

        short shortInt = (short) i;
        System.out.println("int → short : " + shortInt);

        int intDouble = (int) d;
        System.out.println("double → int : " + intDouble);
    }
}
```

