# 12. Java 17 追加内容

- 書籍: Java Silver 対策講座
- シラバス: JavaSilver対策講座（第10回）
- スライド数: 28枚

## 要約

Java SE 17試験で追加された6つの重要文法（switch式、テキストブロック、instanceofのパターンマッチング、レコードクラス、シールクラス、インタフェースのprivateメソッド）を網羅的に学ぶ単元です。

## セクション一覧

### 12-1. ポイント
- switch式 / テキストブロック / パターンマッチング / レコードクラス / シールクラス / privateメソッド

### 12-2. switch式
- `->` ラベルで暗黙break。値を返すため `default` 必須。ブロック内は `yield` で値を返す（`null` は `NullPointerException` となり `default` では拾えない）。

### 12-3. テキストブロック (`"""`)
- 開始 `"""` 直後は改行必須。終了 `"""` の位置で末尾改行の有無とインデント基準が決定。行末 `\` で行連結、`\s` で末尾スペース保持。

### 12-4. パターンマッチング (`instanceof`)
- `if (obj instanceof String s)` で判定と代入を同時実行。`&&` との併用や否定+`return`後のスコープ利用が可能。`null` は常に `false`、常にマッチする比較（`obj instanceof Object s`）はコンパイルエラー。

### 12-5. レコードクラス (`record`)
- `java.lang.Record` 継承の `final` クラス。`private final` フィールド、同名 `public` アクセサ、標準コンストラクタ、`equals`/`hashCode`/`toString` を自動生成。
- コンパクトコンストラクタは引数リスト省略、`this.` 直接代入はコンパイルエラー、標準コンストラクタと併用不可。

### 12-6. シールクラス (`sealed` / `permits`)
- 継承先を `permits` で限定。サブクラスは同一パッケージ/モジュール配置かつ `final` / `sealed` / `non-sealed` のいずれかが必須。

### 12-7. privateメソッド
- インタフェース内の `default` / `static` メソッドの共通処理を `private [static]` メソッドに集約可能。外部や実装クラスから直接呼ぶとコンパイルエラー。
