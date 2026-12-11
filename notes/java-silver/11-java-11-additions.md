# 📘 Java Silver 対策講座 / 11. Java 11 追加内容 勉強ノート

> [📄 完全テキスト](../../text/java-silver/11-java-11-additions.md) ｜ [📝 確認問題](../../quiz/java-silver-quiz.md) ｜ [第10回まとめ](../by-lesson/lesson-10.md)

## ✅ 学習成果チェックリスト（シラバス）

- [ ] LocalDate、LocalTime、LocalDatetimeの利用方法を把握していること。
- [ ] クラスパスとモジュールパスの違いを説明できること。
- [ ] Java11の追加内容理解
- [ ] Java17の追加内容理解

## 📌 単元要約

Java SE 11試験で追加された4つの重要トピック（可変長引数、ローカル変数の型推論var、クラスパスと単一ファイル実行、モジュール・システム）を学ぶ単元です。varの使用可否ルールや、module-info.javaのrequires/exports、名前付き・自動・無名モジュールの違い、jdepsや--module-path/-mなどのコマンドオプションを整理しています。

## 📝 要点サマリー

- 可変長引数（データ型... 変数名）はメソッド内で配列として扱われ、1メソッドに1つまで・必ず引数の最後に記述する
- var（ローカル変数型推論）は初期化が必須で、null初期化・メンバ変数・メソッド引数/戻り値・catchブロックでは使用不可（final varは可、var finalは不可）
- java -cp / -classpath でクラス検索先を指定でき、Java 11からは java ファイル名.java でコンパイルせず先頭クラスのmainを実行可能
- モジュールはパッケージをさらにグループ化する仕組みで、module-info.java に requires（依存モジュール）と exports（公開パッケージ）を記述する
- すべてのモジュールは requires java.base; を暗黙的に行っている
- モジュールの3種類は「名前付きモジュール（module-infoあり・モジュールパス）」「自動モジュール（module-infoなし・モジュールパス）」「無名モジュール（module-infoなし・クラスパス）」
- モジュール関連コマンド：jdeps（依存関係調査）、-p/--module-path、-m/--module（モジュール名/完全修飾クラス名）、--describe-module、--show-module-resolution

## 💻 重要コマンド・コード例

**ページ2（可変長引数）**

```
public class Sample {
    public static void main(String args[]) {
        method(20, 40);
    }
    static void method(int... a) {
        System.out.println(a[0]);      // 20(受け取った引数は配列として扱う)
        System.out.println(a[3]);      // NG(配列同様、存在しない要素では例外が発生)
        System.out.println(a.length);  // 2
    }
}
```

**ページ3（ローカル変数の型推論）**

```
public class Sample {
    var a = 123;          // NG (メンバ変数(インスタンス変数)では使用不可)
    static var b = 456;   // NG (メンバ変数(static変数)では使用不可)
    public static void main(String args[]) {
        var c;            // NG (初期化せず宣言のみでは使用不可)
        var d = 789;      // OK
        var e = "Hello";  // OK
        var f = null;     // NG (null の初期化では型推論できないため使用不可)
        final var g = 123;// OK (定数でも使用可)
        var final h = 456;// NG (finalを使用する際はvarの左側に記述)
    }
}
```

**ページ4（クラスパス）**

```
javac -d クラスファイル出力先 ソースファイル名.java
```

**ページ4（クラスパス）**

```
java -cp ..\bin Main
```

**ページ4（クラスパス）**

```
java ソースファイル名.java
```

**ページ4（クラスパス）**

```
class Sample { }
class Main {
    public static void main(String args[]) { System.out.println("Hello"); }
}
```

**ページ6（モジュール・システム（module-info.javaの構文））**

```
module モジュール名 {
    requires 依存しているモジュール名;
    exports 公開するパッケージ名;
}
```

**ページ7（モジュール・システム（モジュールの種類とコマンド・オプション））**

```
jdeps pkg\sample\main\Main.class
```

**ページ7（モジュール・システム（モジュールの種類とコマンド・オプション））**

```
javac -d . --module-path ..\bin Main.java module-info.java
```

**ページ7（モジュール・システム（モジュールの種類とコマンド・オプション））**

```
java -p ..\bin --module mod.main/pkg.sample.main.Main
```

**ページ7（モジュール・システム（モジュールの種類とコマンド・オプション））**

```
java -p . --describe-module mod.main
```

**ページ7（モジュール・システム（モジュールの種類とコマンド・オプション））**

```
java --show-module-resolution -p ..\bin -m mod.main/pkg.sample.main.Main
```

## 📖 重要用語の解説

| 用語 | 意味・解説 |
|---|---|
| 可変長引数 (データ型... 変数名) | メソッドの引数を可変個受け取り、メソッド内で配列として扱える構文。引数リストの最後に1つだけ記述可能。 |
| var（ローカル変数の型推論） | JDK 10で導入。ローカル変数宣言時に右辺の初期値から型を推論する。初期化必須・null不可・メンバ変数や引数には不可。 |
| -classpath / -cp | javaコマンド等でクラスファイルの検索先（クラスパス）を指定するオプション。 |
| Launch Single-File Source-code Programs | Java 11で導入された、java ソースファイル名.java でコンパイルせずに先頭クラスのmainを実行できる機能。 |
| module-info.java | モジュールの宣言（module名、requires、exports等）を記述するファイル。 |
| requires / exports | module-info.java内のディレクティブ。requiresは依存するモジュール名、exportsは外部に公開するパッケージ名を指定する。 |
| 名前付き / 自動 / 無名モジュール | 名前付きはmodule-infoあり（モジュールパス）、自動はmodule-infoなし（モジュールパス）、無名はmodule-infoなし（クラスパス）。 |
| jdeps / -p / -m | jdepsは依存関係を調べるコマンド、-p（--module-path）はモジュールパス指定、-m（--module）はモジュール名/mainクラス指定。 |

## ✍️ 自分のメモ

> ここに分からなかった点・覚えたいことを書く
