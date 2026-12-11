# 📝 第10回：[Java Silver] Java8のAPI Java11追加内容 Java17追加内容 確認問題

> [📚 総合目次](../../README.md) ｜ [📗 第10回 まとめノート](../../notes/by-lesson/lesson-10.md)
- 収録単元: 3 単元 ／ 問題数: **13 問**
- 答えと解説は `<details>` をクリックすると開きます。

## 10. Java 8 のAPI（第10回）

> 復習リンク: [📘 単元勉強ノート](../../notes/java-silver/10-java-8-api.md) ｜ [📄 テキスト](../../text/java-silver/10-java-8-api.md)

### 問1（通し #1）【選択】

LocalDate date = new LocalDate(2024, 1, 1); をコンパイル・実行したときの結果として正しいものはどれか？

- A. 2024-01-01 のインスタンスが生成される
- B. コンパイルエラーになる
- C. 実行時エラーになる
- D. null が代入される

<details><summary>答えと解説</summary>

**答え:** B. コンパイルエラーになる

LocalDate/LocalTime/LocalDateTimeはnewで直接インスタンス化できずコンパイルエラーになります。LocalDate.of(2024, 1, 1)を使用します。

</details>

### 問2（通し #2）【選択】

LocalDate d = LocalDate.of(2016, 12, 31); d.plusDays(1); System.out.println(d); の出力結果として正しいものはどれか？

- A. 2017-01-01
- B. 2016-12-31
- C. 2016-12-32
- D. 実行時エラー

<details><summary>答えと解説</summary>

**答え:** B. 2016-12-31

LocalDateは不変（イミュータブル）オブジェクトであるため、plusDays(1)の戻り値を受け取らない限り元の変数dの値は2016-12-31のまま変わりません。

</details>

### 問3（通し #3）【穴埋め】

LocalTime.of(24, 0) のように時刻として不自然な数値を指定した場合、コンパイルは通るが [ ____ ] エラーが発生する。

<details><summary>答えと解説</summary>

**答え:** 実行時

引数の型はintで正しいためコンパイルは通りますが、24時・65分・13月・32日などの不正値は実行時エラーになります。

</details>

### 問4（通し #4）【選択】

DateTimeFormatterクラスが所属するパッケージはどれか？

- A. java.time
- B. java.time.format
- C. java.util
- D. java.text

<details><summary>答えと解説</summary>

**答え:** B. java.time.format

DateTimeFormatterはjava.timeではなくjava.time.formatパッケージに所属します。

</details>

## 11. Java 11 追加内容（第10回）

> 復習リンク: [📘 単元勉強ノート](../../notes/java-silver/11-java-11-additions.md) ｜ [📄 テキスト](../../text/java-silver/11-java-11-additions.md)

### 問1（通し #5）【選択】

ローカル変数の型推論 var を用いた記述のうち、コンパイルエラーにならないものはどれか？

- A. var a = null;
- B. var b; b = 10;
- C. final var c = 123;
- D. var final d = 456;

<details><summary>答えと解説</summary>

**答え:** C. final var c = 123;

varは初期化必須かつnull不可であり、finalを付ける場合は var の左側に記述します。

</details>

### 問2（通し #6）【選択】

可変長引数のメソッド定義として正しいものはどれか？

- A. void method(int... a, String s) {}
- B. void method(String... s, int... a) {}
- C. void method(String s, int... a) {}
- D. void method(int a...) {}

<details><summary>答えと解説</summary>

**答え:** C. void method(String s, int... a) {}

可変長引数は「データ型... 変数名」で記述し、1メソッドにつき1つまで・必ず引数リストの最後に配置します。

</details>

### 問3（通し #7）【穴埋め】

すべてのモジュールは、java.langやjava.utilなどを含む [ ____ ] モジュールを暗黙的に requires している。

<details><summary>答えと解説</summary>

**答え:** java.base

java.baseはすべてのモジュールが暗黙的に依存する基本モジュールです。

</details>

### 問4（通し #8）【選択】

module-info.class を持たず、モジュールパス（--module-path）上に配置されたモジュールの名称はどれか？

- A. 名前付きモジュール
- B. 自動モジュール
- C. 無名モジュール
- D. 暗黙モジュール

<details><summary>答えと解説</summary>

**答え:** B. 自動モジュール

module-info.classがなくモジュールパス上にあるのが自動モジュール、クラスパス上にあるのが無名モジュールです。

</details>

## 12. Java 17 追加内容（第10回）

> 復習リンク: [📘 単元勉強ノート](../../notes/java-silver/12-java-17-additions.md) ｜ [📄 テキスト](../../text/java-silver/12-java-17-additions.md)

### 問1（通し #9）【選択】

Java 17のswitch式において、caseブロック内で複数の処理を行った後に値を返すために使用するキーワードはどれか？

- A. return
- B. break
- C. yield
- D. continue

<details><summary>答えと解説</summary>

**答え:** C. yield

switch式のブロック {} 内から値を返すには yield を使用します。breakで値を返そうとするとコンパイルエラーになります。

</details>

### 問2（通し #10）【選択】

シールクラス sealed class A permits B {} を継承するサブクラスBの宣言として、コンパイルエラーになるものはどれか？

- A. final class B extends A {}
- B. non-sealed class B extends A {}
- C. sealed class B extends A permits C {}
- D. class B extends A {}

<details><summary>答えと解説</summary>

**答え:** D. class B extends A {}

シールクラスのサブクラスには final / sealed / non-sealed のいずれかを必ず指定する必要があります。

</details>

### 問3（通し #11）【穴埋め】

テキストブロックにおいて、行末に [ ____ ] を記述するとその行の改行を入れずに次の行と連結することができる。

<details><summary>答えと解説</summary>

**答え:** \

行末のバックスラッシュ（\）は改行を抑制して次行と連結し、\s は末尾の空白1文字を明示的に出力します。

</details>

### 問4（通し #12）【選択】

レコードクラスのコンパクトコンストラクタに関する説明として正しいものはどれか？

- A. 通常のクラスでも使用できる
- B. 標準コンストラクタと両方同時に定義できる
- C. this.name = name; のように直接コンポーネントフィールドへ代入するとコンパイルエラーになる
- D. 引数リストを必ず省略せずに記述する必要がある

<details><summary>答えと解説</summary>

**答え:** C. this.name = name; のように直接コンポーネントフィールドへ代入するとコンパイルエラーになる

コンパクトコンストラクタはレコード専用で、引数リストを省略し仮引数を書き換えます。this.への直接代入はコンパイルエラーになります。

</details>

### 問5（通し #13）【選択】

Object obj = "hello"; に対して、コンパイルエラーになるinstanceofパターンマッチングはどれか？

- A. if (obj instanceof String s) {}
- B. if (obj instanceof String s && s.length() > 0) {}
- C. if (obj instanceof Object s) {}
- D. if (!(obj instanceof String s)) { return; }

<details><summary>答えと解説</summary>

**答え:** C. if (obj instanceof Object s) {}

Object型の変数に対して instanceof Object s のように常にマッチする比較はコンパイルエラーになります。

</details>
