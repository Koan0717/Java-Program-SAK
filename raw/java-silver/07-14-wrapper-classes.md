# 7-14. ラッパークラス

## スライド 1: ラッパークラスと基本データ型への変換
### ラッパークラス
オブジェクト参照型から基本データ型にキャストすることもできます。その場合、**ラッパークラス**を使用します。
例えば、コマンドライン引数から数字を入力し、それを計算し結果を表示するプログラムを作成しようとした場合、コマンドライン引数からは、`String`型で入力されます。そのままでは計算することができないため、数値に変換します。

```java
基本データ型 変数 = ラッパークラス.parseXXX(String s);
```

| 元の基本データ型 | ラッパークラス |
|---|---|
| `byte` | `Byte(byte value)` , `Byte(String s)` |
| `short` | `Short(short value)` , `Short(String s)` |
| `char` | `Character(char value)` |
| `int` | `Integer(int value)` , `Integer(String s)` |
| `long` | `Long(long value)` , `Long(String s)` |
| `float` | `Float(float value)` , `Float(String s)` |
| `double` | `Double(double value)` , `Double(String s)` |
| `boolean` | `Boolean(boolean value)` , `Boolean(String s)` |

- `double`型に変換するのであれば、`Double`クラスから`parseDouble`メソッドを呼び出し変換します。
- `char`型はこの構文ではないので気をつけましょう。
