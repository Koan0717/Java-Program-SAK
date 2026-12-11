# 7-11. 基本データ型の型変換

## スライド 1: 基本データ型の型変換（拡大変換のルール）
### 基本データ型の型変換
基本型の型変換は**拡大変換のルール**で行われます。Java実行環境がデータ格納領域がより広い型への変換を要求した時に、暗黙的な型変換が行われます。前のページの図6-1の通り図の上の型から下の型への変換は可能ですが、下から上への暗黙の変換はできずコンパイルエラーとなります。

| 変換元の基本型 | 型変換が可能な変更先の基本型 |
|---|---|
| `boolean` | なし |
| `char` | `int`, `long`, `float`, `double` |
| `byte` | `short`, `int`, `long`, `float`, `double` |
| `short` | `int`, `long`, `float`, `double` |
| `int` | `long`, `float`, `double` |
| `long` | `float`, `double` |
| `float` | `double` |
| `double` | なし |

[図解] 小さな箱（`int`）から大きな箱（`double`）へ矢印が向かう図：「大きな箱に移し替えるようなイメージ」。

## スライド 2: 基本データ型の型変換の使用例（Sample6_12.java）
```java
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
○ `Sample6_12.java`の実行結果
```text
int → double : 5.0
double → char :
```

## スライド 3: 基本データ型のキャスト
### 基本データ型のキャスト
キャストは、明示的に型の変換を行います。暗黙的な型変換では、不可能だった変換が可能となります。
キャストの型変換（キャスト演算子）の構文は、以下の通りとなります。

```java
(変換したい型) 変換元の変数;
```

暗黙的な型変換では、格納領域が大きい方へ型変換を行いました。つまり、キャストでは格納領域が大きい方から小さい方へ変換します。そのため、データによってはあふれてしまうことがあります。

[図解] `5.0 ÷ 2.0` の結果を`int`型の箱に入れると「2」が入り、小数部分の「0.5」が箱からあふれ出るイラスト。

## スライド 4: 基本データ型のキャスト使用例（Sample6_13.java）
```java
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
○ `Sample6_13.java`の実行結果
```text
int → short : 10
double → int : 2
```
`double`から`int`に変換する場合は、小数点以下は表示されません。
