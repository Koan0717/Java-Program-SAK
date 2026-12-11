# 4. Javaアルゴリズム

## 概要
Javaにおけるフロー制御（条件分岐・繰り返し）を学びます。論理演算子（`&` と `&&` の短絡評価）、`if` / `else if` / 条件演算子 / `switch`、`for` / `while` / `do-while` / ネスト、および `break` / `continue` / ラベルによるループ制御を習得します。

---

## スライド内容

### 4-1. ポイント
論理演算子、条件分岐（if文、else-if文、switch文）、繰り返し文（for文、while文、do-while文）。

### 4-2. 論理演算子
- `&` は左辺が `false` でも右辺を評価する。
- `&&` は左辺が `false` の時点で右辺を評価しない（短絡評価）。

```java
public class Sample3_1 {
    public static void main(String args[]) {
        int a = 5, b = 5;
        boolean b1 = a++ < 5 & b++ < 5;  // false, a=6, b=6
        b1 = a++ < 5 && b++ < 5;         // false, a=7, b=6
    }
}
```

### 4-3〜4-7. フロー制御と条件分岐（if / else if / 条件演算子 / switch）
- `if` 文の条件式は `boolean` 値になる式が必須。`{}` 省略時は直後の1文のみ条件対象。
- 条件演算子（三項演算子）：`条件式 ? 式1 : 式2`
- `switch` 文：`case` ごとに分岐し、`break;` で抜ける。一致しない場合は `default`。

### 4-8〜4-11. 繰り返し文（for / while / do-while / ネスト）
- `for` 文：初期化はループ外でも可。条件式を省略すると無限ループ。
- `while` 文：前判定ループ。`while(false)` はコンパイルエラー。
- `do-while` 文：後判定ループ。最低1回の実行を保証。
- ネスト：二重 `for` 文などで九九の表を作成可能。

### 4-12〜4-14. break文・continue文・ラベル・まとめ
- `break;`：最も近いループを抜ける。
- `continue;`：残りの処理をスキップして次の繰り返しへ（ループ外ではコンパイルエラー）。
- ラベル：`label1: for (...) { for (...) { break label1; } }` で外側のループを一気に抜ける。
