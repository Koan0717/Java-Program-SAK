# Java Silver 対策講座 / 11. Java 11 追加内容

- **教科書**: Java Silver 対策講座
- **シラバス区分**: JavaSilver対策講座
- **対応回次**: 第10回
- **ページ数**: 7 ページ
- **取得日時**: 2026-12-10T07:30:35.767Z
- **URL**: https://app.bookns.jp/
- **学習リンク**: [📘 単元勉強ノート](../../notes/java-silver/11-java-11-additions.md) ｜ [📝 確認問題](../../quiz/java-silver-quiz.md)

## 📌 単元の概要

Java SE 11試験で追加された4つの重要トピック（可変長引数、ローカル変数の型推論var、クラスパスと単一ファイル実行、モジュール・システム）を学ぶ単元です。varの使用可否ルールや、module-info.javaのrequires/exports、名前付き・自動・無名モジュールの違い、jdepsや--module-path/-mなどのコマンドオプションを整理しています。

## 📑 節一覧

1. **11-1. ポイント**（p.1 / 1枚）
2. **11-2. 可変長引数**（p.2 / 1枚）
3. **11-3. ローカル変数の型推論**（p.3 / 1枚）
4. **11-4. クラスパス**（p.4 / 1枚）
5. **11-5. モジュール・システム**（p.5〜7 / 3枚）

---

## 11-1. ポイント

### ページ 1：Java SE 11 追加内容 - ポイント

JavaSE 11 の追加内容について:
- 可変長引数
- ローカル変数の型推論
- クラスパス
- モジュール・システム

## 11-2. 可変長引数

### ページ 2：可変長引数

今まで定義してきたメソッドは引数の数が固定されていましたが、これを可変に扱えるように定義する方法として可変長引数があります。
書式: [アクセス修飾子] 戻り値 メソッド名 (データ型... 変数名) { 処理 }

可変長引数の使用に関するルール:
- データ型の異なる引数を併用できる。併用した場合は必ず引数の最後に記述する。
  例) void method (String s, int... a) { } // OK
  例) void method (int... a, String s) { } // NG（可変長引数は最後に置く必要がある）
- 可変長引数は1つしか使用できない
  例) void method(String... s, int... a) { } // NG

サンプル解説: 受け取った引数は配列として扱う（a[0]は20、a.lengthは2、存在しない要素a[3]では配列同様に例外が発生）。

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

## 11-3. ローカル変数の型推論

### ページ 3：ローカル変数の型推論

JDK10より、Local-Variable Type Inference（ローカル変数型推論）が使用できます。
ローカル変数の宣言時に特定のデータ型を指定せず、var を使用できます。初期化時の右辺の値から左辺のデータ型を推論することができます。
例) var num = 10; （num は int型）

for文、拡張for文、try-with-resources文内を含めたローカル変数の初期化時にvarを使用することができますが、メソッドの引数、コンストラクタの引数、メソッドの戻り値、メンバ変数、catchブロックでは使用できません。

サンプル解説:
- var a = 123; / static var b = 456; → NG（メンバ変数では使用不可）
- var c; → NG（初期化せず宣言のみでは使用不可）
- var d = 789; / var e = "Hello"; → OK
- var f = null; → NG（nullの初期化では型推論できないため使用不可）
- final var g = 123; → OK（定数でも使用可）
- var final h = 456; → NG（finalはvarの左側に記述）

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

## 11-4. クラスパス

### ページ 4：クラスパス

ソースのコンパイル・実行コマンド:
- コンパイル: javac -d クラスファイル出力先 ソースファイル名.java
- 実行: java 完全修飾クラス名

javacコマンドでは「-d」オプションを指定することで、パッケージ名に対応したディレクトリを必要に応じて作成します。また、コンパイルするソースファイルをスペース区切りで複数指定することも可能です。
javaコマンドでは実行するクラス名を指定しますが、そのクラスの検索先（クラスパス）を指定することができます。
- -classpath（または、-cp）: クラスファイルを検索する位置を指定（例: java -cp ..\bin Main）

Java 11 から「Launch Single-File Source-code Programs」が導入され、一定のルールに従って書かれたコードはコンパイルせずに実行することが可能になりました。
例) java ソースファイル名.java
ソースファイル内の先頭に記述されたクラスのmainメソッドが実行されるため、先頭クラス（class Sample {}）にmainメソッドがなく2番目のクラス（class Main）にmainメソッドがある場合はエラーとなります。

```
javac -d クラスファイル出力先 ソースファイル名.java
```

```
java -cp ..\bin Main
```

```
java ソースファイル名.java
```

```
class Sample { }
class Main {
    public static void main(String args[]) { System.out.println("Hello"); }
}
```

## 11-5. モジュール・システム

### ページ 5：モジュール・システム（目的と概要）

Java 9 より、モジュール・システムが導入されました。プログラムの最小単位としてクラスが存在し、それをグループ化する役割としてパッケージが用意されています。モジュールはそのパッケージを更にグループ化する仕組みとなります。

モジュール化の主な目的:
- 信頼性の高い構成: モジュール間の依存性を明示的に宣言するメカニズムが提供されるため、コンパイル時と実行時の両方で依存性を認識できる
- 強力なカプセル化: モジュール内のパッケージは、そのモジュールで明示的にエクスポートされた場合のみ他モジュールからアクセスが可能。セキュリティが向上する。
- スケーラブルなJavaプラットフォーム: Java 9以降、基本的なAPIモジュールが分割されており、最適なモジュールの組み合わせでJREを構築できるためJREのサイズを大幅に削減できる。
- プラットフォームの整合性向上: 内部APIは完全にカプセル化され、アプリケーションには非公開にすることができる。
- パフォーマンスの向上: 必要なクラスが特定のモジュール内にしかないことでJVMの最適化手法によるパフォーマンスがさらに向上する。

Java 9以降ではJava SEの基本APIもモジュールに分割されている（例: java.base モジュールには java.lang, java.text, java.util 等が含まれる）。

### ページ 6：モジュール・システム（module-info.javaの構文）

モジュールの宣言は module-info.java というファイル内に記述し、このモジュールに含まれるクラスと module-info.java を併せてコンパイルすることでモジュールを作成できます。
モジュール名にはパッケージ名と同じようにドットで区切った名前を使用できます。

代表的なモジュールディレクティブ:
- requires: このモジュール内のクラスで他のモジュールに含まれるクラスを参照している場合にそのモジュール名を記述する
- exports: モジュール内に含まれる公開したいパッケージ名を記述することで、他モジュールからそのパッケージに含まれるクラスを参照可能にする

また、すべてのモジュールは「requires java.base;」を暗黙的に行っています。

```
module モジュール名 {
    requires 依存しているモジュール名;
    exports 公開するパッケージ名;
}
```

### ページ 7：モジュール・システム（モジュールの種類とコマンド・オプション）

モジュールの3種類:
- 名前付きモジュール: 独自にモジュール名をつけ、依存するモジュールや公開するパッケージを指定している（module-info.classがある）モジュール。モジュールパス（--module-path）上に配置する。
- 自動モジュール: モジュールパス上に存在し、モジュール名を持たない（module-info.classがない）モジュール。全てのパッケージをexportsし、モジュールパス上のすべてのモジュールをrequiresする。
- 無名モジュール: クラスパス上に存在し、モジュール名を持たない（module-info.classがない）モジュール。全てのパッケージをexportsし、モジュールパス上のすべてのモジュールをrequiresする。

モジュールに関するコマンド・オプション:
- jdeps コマンド: 依存するモジュールや必要とするパッケージ名など、指定ファイルの依存関係を調べる（例: jdeps pkg\sample\main\Main.class）
- --module-path（または -p）: アプリケーション・モジュールを検索する位置を指定（例: javac -d . --module-path ..\bin Main.java module-info.java）
- --module（または -m）: モジュール名とエントリ・ポイントとなるクラス（mainクラス）を指定（例: java -p ..\bin --module mod.main/pkg.sample.main.Main）
- --describe-module: モジュール記述子（module-info.java）の情報を表示（例: java -p . --describe-module mod.main）
- --show-module-resolution: モジュールの解決の様子を出力（例: java --show-module-resolution -p ..\bin -m mod.main/pkg.sample.main.Main）

```
jdeps pkg\sample\main\Main.class
```

```
javac -d . --module-path ..\bin Main.java module-info.java
```

```
java -p ..\bin --module mod.main/pkg.sample.main.Main
```

```
java -p . --describe-module mod.main
```

```
java --show-module-resolution -p ..\bin -m mod.main/pkg.sample.main.Main
```

