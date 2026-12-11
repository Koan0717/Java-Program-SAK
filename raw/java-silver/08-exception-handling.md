# 8. 例外処理

- 講座: Java Silver 対策講座（第9回）
- スライド数: 24枚

## 要約

Javaにおける例外の仕組みと階層構造（`Throwable`、`Error`、`Exception`、`RuntimeException`）および checked例外と unchecked例外の違いを学ぶ単元です。`try-catch-finally`ブロック、複数`catch`の記述順、`throws`/`throw`の使い方、オーバーライド時の`throws`制約、Java SE 7以降のマルチキャッチまで、Java Silver試験で頻出のルールを網羅します。

---

## 8-1〜8-4. 例外とは・例外ツリー・標準例外

- **例外**: アプリケーションの実行中に発生する予期せぬ現象（例外がスローされる）。
- **階層構造**: `Throwable`（ルート）
  - `Error`（unchecked・処理任意）: `ExceptionInInitializerError`, `StackOverflowError`, `NoClassDefFoundError`
  - `Exception`
    - `RuntimeException`（unchecked・処理任意）: `ArrayIndexOutOfBoundsException`, `ClassCastException`, `IllegalArgumentException`, `IllegalStateException`, `NullPointerException`, `NumberFormatException`, `IndexOutOfBoundsException`, `ArithmeticException`
    - その他（checked・処理必須）: `IOException`, `ClassNotFoundException`, `FileNotFoundException`

## 8-5. 独自例外クラス
```java
public class MyException extends Exception {}
```
`Throwable`の主なメソッド: `void printStackTrace()`, `String getMessage()`

## 8-6〜8-8. try-catch-finally と複数のcatchブロック
```java
try {
  // 例外が発生する可能性がある処理
} catch (ArrayIndexOutOfBoundsException oe) {
  // サブクラスを先に記述
} catch (IndexOutOfBoundsException ie) {
  // スーパークラスを後に記述
} finally {
  // 例外の有無にかかわらず必ず実行（System.exit()時を除く）
}
```

## 8-9〜8-10. throws と throw
- `throws`: メソッド宣言に記述し、例外処理を呼び出し元へ委譲する。
- `throw`: メソッド内で `throw new ArithmeticException("数字は0では割れません。");` のように明示的に例外を発生させる。

## 8-11〜8-12. ライブラリ利用・オーバーライド時のthrows・マルチキャッチ
- **オーバーライド時のthrows**: 親メソッドと同じ例外・そのサブクラス・throwsなし・`RuntimeException`系のみ許可（親より広いchecked例外や無関係なchecked例外はNG）。
- **マルチキャッチ**: `catch (FileNotFoundException | ArithmeticException e)`。継承関係にある例外クラス同士（例: `FileNotFoundException | IOException`）は列記不可（コンパイルエラー）。
