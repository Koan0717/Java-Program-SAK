# 📘 Java Silver 対策講座 / 7-11. 基本データ型の型変換 勉強ノート

> [📄 完全テキスト](../../text/java-silver/07-11-primitive-type-conversion.md) ｜ [📝 確認問題](../../quiz/java-silver-quiz.md) ｜ [第8回まとめ](../by-lesson/lesson-08.md)

## ✅ 学習成果チェックリスト（シラバス）

- [ ] インタフェースの特徴を説明できること。
- [ ] 基本データ型およびオブジェクト参照型の型変換を把握すること。

## 📌 単元要約

基本データ型の暗黙的な型変換は「拡大変換のルール」に従い、より広い型（例: int→double）へ自動変換されます（booleanは変換不可）。一方、広い型から狭い型へ変換するにはキャスト演算子「(変換したい型) 変数」を使いますが、double→intのように小数点以下が切り捨てられたりデータがあふれたりする点に注意が必要です。

## 📝 要点サマリー

- 基本データ型の暗黙的な型変換は拡大変換のルールで行われる（例: char→int/long/float/double、int→long/float/double）
- boolean型は他の基本データ型へ暗黙的な型変換ができない
- 格納領域の広い型から狭い型への暗黙的変換はコンパイルエラーになる
- キャスト演算子は「(変換したい型) 変換元の変数」と記述する
- floatやdoubleからintへキャストすると小数点以下は切り捨てられる（データあふれに注意）

## 💻 重要コマンド・コード例

**ページ2（基本データ型の型変換の使用例（Sample6_12.java））**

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

**ページ3（基本データ型のキャスト）**

```
(変換したい型) 変換元の変数;
```

**ページ4（基本データ型のキャスト使用例（Sample6_13.java））**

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

## 📖 重要用語の解説

| 用語 | 意味・解説 |
|---|---|
| 拡大変換 | 基本データ型において、格納領域が狭い型からより広い型へ暗黙的に変換するルール。 |
| キャスト演算子 ((型) 値) | 明示的に型変換を行うための演算子。格納領域の狭い型への変換を可能にする。 |

## ✍️ 自分のメモ

> ここに分からなかった点・覚えたいことを書く
