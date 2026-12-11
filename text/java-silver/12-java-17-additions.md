# Java Silver 対策講座 / 12. Java 17 追加内容

- **教科書**: Java Silver 対策講座
- **シラバス区分**: JavaSilver対策講座
- **対応回次**: 第10回
- **ページ数**: 28 ページ
- **取得日時**: 2026-12-10T07:33:20.679Z
- **URL**: https://app.bookns.jp/
- **学習リンク**: [📘 単元勉強ノート](../../notes/java-silver/12-java-17-additions.md) ｜ [📝 確認問題](../../quiz/java-silver-quiz.md)

## 📌 単元の概要

Java SE 17試験で追加された6つの重要文法（switch式、テキストブロック、instanceofのパターンマッチング、レコードクラス、シールクラス、インタフェースのprivateメソッド）を網羅的に学ぶ単元です。各構文のコンパイルエラー条件（switch式のdefault必須・yield、テキストブロックの開始直後改行、コンパクトコンストラクタでのthis禁止、シールクラスサブクラスの修飾子必須など）を重点的に整理しています。

## 📑 節一覧

1. **12-1. ポイント**（p.1 / 1枚）
2. **12-2. switch式**（p.2〜6 / 5枚）
3. **12-3. テキストブロック**（p.7〜11 / 5枚）
4. **12-4. パターンマッチング**（p.12〜16 / 5枚）
5. **12-5. レコードクラス**（p.17〜23 / 7枚）
6. **12-6. シールクラス**（p.24〜26 / 3枚）
7. **12-7. privateメソッド**（p.27〜28 / 2枚）

---

## 12-1. ポイント

### ページ 1：Java SE 17 追加内容 - ポイント

Java SE 17 で追加・強化された新しい文法やAPI:
- switch式 → 式として値を返せる新しい書き方。冗長なコードを短くし、バグを減らせる。
- テキストブロック → 複数行文字列を """ で囲んで記述可能。SQLやJSONの埋め込みがシンプルに。
- パターンマッチング → 型チェックとキャストを一度に行える。冗長なダウンキャストが不要になる。
- レコードクラス → データ保持用クラスを最小限のコードで定義可能。イミュータブル設計に最適。
- シールクラス → クラスの継承関係を制御できる。拡張を制限し、設計の意図を明確にできる。
- privateメソッド → 外部に公開しないメソッド。最小公開の原則でAPIを安定させ、可読性を高める。

## 12-2. switch式

### ページ 2：矢印演算子を用いたswitchラベル

Java14からswitch文やswitch式では以前までの「:」の代わりとして「->」が使用可能になった。「->」を使用することで一致するcase処理のみが実行される（暗黙のbreakを実現）。
構文:
① case 定数 -> 処理内容;
② default -> 処理内容;
カンマ区切りで複数定数を1つのcaseにまとめられ、例外をスローすることも可能。

```
public class Main {
    public static void main(String[] args) {
        String s = "A";
        switch (s) {
            case "A", "B" -> System.out.println("A-B"); // 今回はこの処理のみが実行される。
            case "C", "D" -> System.out.println("C-D");
            case "E", "F" -> System.out.println("E-F");
            default -> throw new RuntimeException("N/A"); // 例外をスローすることも可能。
        }
    }
}
```

### ページ 3：switch式（構文とyield・default必須）

Java14からswitch文が「式」として使用可能になり、実行結果の値を直接変数に代入したり、メソッドの引数に渡せるようになった。
構文:
① case : 処理 yield 戻す値;
② case 定数 -> 処理 戻す値;
ブロックを使用して複数の処理を行う場合は{}内に yield を用いて戻す値を指定する。
switch文との違いとして、switch式では必ず戻す値が必要となるため、default処理は必須となる。

### ページ 4：switch式による変数への代入の例①

gradeの値に応じてscoreに値を代入するswitch式の例。defaultは必須で、なしの場合はコンパイルエラー。実行結果: Score: 80。

```
public class Sample {
    public static void main(String[] args) {
        String grade = "B";
        int score = switch (grade) { // switch式 : grade の値に応じて score に値を代入
            case "A" -> 100;
            case "B" -> 80;
            case "C" -> 60;
            default  -> 0; // defaultは必須、なしの場合はコンパイルエラー
        };
        System.out.println("Score: " + score);
    }
}
```

### ページ 5：switch式による変数への代入の例②（ブロック＋yield）

単純なケースはアローで即値を返し、複数の処理をしたいときはブロック {} + yield で最終値を返す（breakではコンパイルエラー）。実行結果: Score: 65（および「Cは救済加点を適用」）。

```
public class Sample {
    public static void main(String[] args) {
        String grade = "C";
        int score = switch (grade) {
            case "A", "B" -> 90; // 単純なケースはアローで即値を返す
            case "C" -> {        // 複数の処理をしたいときはブロック + yield
                System.out.println("Cは救済加点を適用");
                int base = 60;
                int bonus = 5;
                yield base + bonus; // このブロックの最終値をyieldで返す breakではコンパイルエラー
            }
            default -> 0;
        };
        System.out.println("Score: " + score);
    }
}
```

### ページ 6：switch式にnullを渡した場合の例

switchの評価（マッチ処理）に入る前にNullPointerExceptionが発生するため、defaultでカバーができない。tryブロックの外で変数を宣言し、tryとcatchの両方で代入する形にする。実行結果は -1。

```
public class Demo {
    public static void main(String[] args) {
        String s = null;
        int score; // 先に宣言しておくのがコツ
        try {
            score = switch (s) { // ここでNullPointerException発生
                case "A", "B" -> 80;
                default -> 0;    // NullPointerExceptionのときはdefaultでは拾えない
            };
        } catch (NullPointerException e) { // ここでcatchされる
            score = -1; // フォールバック値を自分で入れる
        }
        System.out.println(score); // 実行結果は -1
    }
}
```

## 12-3. テキストブロック

### ページ 7：テキストブロック（基本構文とルール）

Java15より、"""（ダブルクォーテーション3つ）で囲んだ範囲が複数行の文字列リテラルとして扱えるようになった。+連結やエスケープ処理が不要になり、HTMLやSQLを直感的に記述できる。
ルール:
- 開始の """ の直後に文字列を記述するとコンパイルエラー（スペースやタブなどの改行以外の空白文字は記述可能）。
- 終了の """ は文字列の直後に記述可能だが、その場合は文字列末尾に \n（改行）が入らない点に注意。
- 各行末に記述されたスペースは無視される。無視しない場合は行末に \s を記述する。

### ページ 8：従来の文字列とテキストブロックの比較

JSONの例（改行とダブルクォート）やメッセージ＋パスの例。ダブルクォートのエスケープは不要だが、バックスラッシュ（\）のエスケープは従来同様に必要。equals()で比較するとどちらもtrue。

```
public class TextBlockCompare {
    public static void main(String[] args) {
        // ① JSONの例 : 改行とダブルクォート
        String jsonOld = "{\n  \"id\": 1,\n  \"name\": \"Alice\"\n}";
        String jsonTB = """
{
  "id": 1,
  "name": "Alice"
}""";
        System.out.println(jsonOld.equals(jsonTB)); // 出力結果はtrue
        // ② メッセージ+パスの例 : ダブルクォートは不要、バックスラッシュは従来同様に必要
        String msgOld = "He said \"Hello\".\nC:\\tools\\bin\\java.exe";
        String msgTB = """
He said "Hello".
C:\\tools\\bin\\java.exe""";
        System.out.println(msgOld.equals(msgTB)); // 出力結果はtrue
    }
}
```

### ページ 9：テキストブロックの使用例①（末尾改行の有無）

終了の """ を次の行に置いた String a は末尾に改行が1つ入り length() は 6（"A\nB\nC\n"）、最終行の直後に置いた String b は末尾に改行が入らず length() は 5（"A\nB\nC"）。

```
public class Case1 {
    public static void main(String[] args) {
        String a = """ // 開始時の """ の直後に文字列を記述するとコンパイルエラー
            A
            B
            C
            """; // 末尾に改行が1つ入る
        String b = """
            A
            B
            C"""; // 末尾に改行は入らない
        System.out.println(a.length()); // 6 ("A\nB\nC\n")
        System.out.println(b.length()); // 5 ("A\nB\nC")
    }
}
```

### ページ 10：テキストブロックの使用例②（インデントの基準位置）

テキストブロック終了時の """ の位置を含めて、一番浅いインデント位置に統一される（左端が自然にそろって出力される）。テキストブロック内の " はエスケープ不要だが、""" を含めたい場合はいずれかの " をエスケープする必要がある。

```
public class Case2 {
    public static void main(String[] args) {
        String json = """
            {
              "id": 123,
              "name": "Alice"
            }
            """;
        System.out.println(json); // 左端が自然にそろって出る
    }
}
```

### ページ 11：テキストブロックの使用例③（行連結\と末尾空白\s）

行末に \ を記述すると、その行の改行を入れずに次行と連結する（"ABCDEFGHI"）。末尾のスペースは通常無視されるため、\s で明示的に空白1つを出力できる（'end-of-line '）。

```
public class Case3 {
    public static void main(String[] args) {
        String joined = """
            ABC\
            DEF\
            GHI
            """;
        System.out.println(joined); // "ABCDEFGHI"

        String trail = """
            end-of-line\s
            """;
        System.out.println("'" + trail + "'"); // 'end-of-line ' (末尾に空白1つ)
    }
}
```

## 12-4. パターンマッチング

### ページ 12：instanceofによる型の比較とパターンマッチング

従来は「変数名 instanceof クラスまたはインタフェース名」でbooleanを返し、ClassCastExceptionを回避していた。Java16以降では「変数名 instanceof パターン変数宣言」でパターンマッチングが可能になった。オブジェクトがnull以外でマッチし結果がtrueの場合のみパターン変数に代入され、falseの場合は初期化されない。型比較と同時にキャストも可能になる。

### ページ 13：従来のinstanceofとJava16以降の比較

従来はif (obj instanceof String)の後に String s = (String) obj; と明示的キャストが必要だったが、Java16以降は if (obj instanceof String s) で判定と同時にsへ代入できキャスト不要で安全。

```
// 従来のinstanceofの使用例
Object obj = "hello";
if (obj instanceof String) {
    String s = (String) obj; // 明示的なキャストが必要
    System.out.println(s.toUpperCase());
}
```

```
// Java16以降のinstanceofの使用例
Object obj = "hello";
if (obj instanceof String s) { // 判定と同時に s へ代入
    System.out.println(s.toUpperCase()); // キャスト不要で安全
}
```

### ページ 14：instanceofと&&・nullの使用例

「&&」の左側「instanceof」が先に評価され真になった場合のみ右側を評価するため、if (obj instanceof String s && s.length() >= 5) のように併用できる。
また、instanceofはnullに対して常にfalseを返す。

```
Object obj = "alpha";
if (obj instanceof String s && s.length() >= 5) { // 左で代入→右でその s を使用
    System.out.println(s.substring(0, 5)); // alpha
}
```

```
Object obj = null;
System.out.println(obj instanceof String); // false
```

### ページ 15：instanceofのスコープ①（ifブロック内のみ有効）

パターン変数sはtrueの場合のみ初期化されるため、if (obj instanceof String s) { ... } のブロック内でのみ使用可能。ブロックの外でsを使うとコンパイルエラー。

```
Object obj = "hi";
if (obj instanceof String s) { // true のブロック内だけで s が有効
    System.out.println(s.toUpperCase()); // 出力結果 "HI"
}
// System.out.println(s); // ここでは s は使えない（コンパイルエラー）
```

### ページ 16：instanceofのスコープ②（ifブロック外で有効・常にマッチする比較）

if (!(obj instanceof String s)) { return; } の場合、ifブロックを抜けた後はsが確実に初期化済みなのでifブロックの外側で使用可能。
また、if (obj instanceof Object s) {} のように常にマッチする比較はコンパイルエラーとなる。

```
Object obj = "hello";
if (!(obj instanceof String s)) { // ここが true なら戻る（s は未定義のまま）
    return;
}
System.out.println(s.length()); // 5（ここでは s が使える）
```

```
if (obj instanceof Object s) {} // 常にマッチする比較はコンパイルエラー
```

## 12-5. レコードクラス

### ページ 17：レコードクラス（概要と暗黙生成メンバ）

レコードクラスはイミュータブルなデータを保持する目的でJava16以降に正式導入された。
構文: アクセス修飾子 record レコード名 (コンポーネント) { 本文 }
コンパイルすると java.lang.Record クラスを継承した同名finalクラスとなり、以下が暗黙的に生成される:
- コンポーネントごとに2つのメンバ: private finalな変数（コンポーネントフィールド）、publicなアクセサメソッド
- 標準コンストラクタ
- hashCode()メソッドとequals()メソッド
- toString()メソッド

### ページ 18：レコードクラスの宣言と生成イメージ

public record Item(int id) {} を宣言すると、public final class Item extends Record として private final int id、標準コンストラクタ public Item(int id)、変数と同名のpublicアクセサ public int id()、equals/hashCode/toString が自動生成される。

```
public record Item(int id) {}
```

### ページ 19：レコードクラスのコンストラクタ（標準コンストラクタ）

標準コンストラクタを明示的に宣言する場合のルール:
- すべてのコンポーネントを明示的に初期化する必要がある。
- 引数の数・型・順番だけでなく仮引数の名前もコンポーネント名と完全一致させる必要がある。

```
public record Person(String name, int age) {
    public Person(String name, int age) {
        this.name = name.trim(); // 明示代入が必要
        this.age = age;
    }
}
```

### ページ 20：レコードクラスのコンストラクタ（コンパクトコンストラクタ）

コンパクトコンストラクタでは引数リストや this.フィールド = 引数 の記述を省略でき、特別な初期化処理（仮引数の書き換えや検証）のみ記述する。this.name = name; のように直接代入するとコンパイルエラー。標準コンストラクタとコンパクトコンストラクタはどちらか一方のみ記述可能で、レコードクラスでのみ使用可能。

```
public record Person(String name, int age) {
    public Person { // 引数リストを省略（暗黙に name, age が渡ってくる）
        name = Objects.requireNonNull(name).trim(); // 仮引数を書き換える
        if (age < 0) age = 0;
        // this.name = name; // 記述不要（コンパイルエラー）
    }
}
```

### ページ 21：レコードクラスのメンバ①

レコードクラスの本文では、標準/コンパクトコンストラクタ、staticフィールド/static初期化子、インスタンスメソッド、staticメソッド、明示的なアクセサ（引数なし・戻り値一致・public）、明示的なequals/hashCode/toString、ネスト型（class/interface/enum/record）を宣言可能。

```
public record Box(int width, int height) {
    public static final String KIND;
    static { KIND = "RECT"; }
    public int area() { return width * height; }
```

### ページ 22：レコードクラスのメンバ②（staticメソッド・アクセサ/equals等のオーバーライド）

Boxレコードにstaticメソッド square(int a)、アクセサ width() の上書き、equals / hashCode / toString のオーバーライドを記述した例。

```
    public static Box square(int a) { return new Box(a, a); }
    @Override
    public int width() {
        System.out.println("[access] width=" + width);
        return width;
    }
    @Override
    public boolean equals(Object o) {
        if (this == o) return true;
        return (o instanceof Box b) && width == b.width && height == b.height;
    }
    @Override
    public int hashCode() { return java.util.Objects.hash(width, height); }
    @Override
    public String toString() { return "Box(" + width + "x" + height + ")"; }
```

### ページ 23：レコードクラスのメンバ③（ネスト型とmainでの利用例）

レコード内にネストinterface/static class/enum/recordを定義し、mainメソッドでBoxのメソッドやstaticメンバを呼び出す例。

```
    public interface Taggable { String tag(); }
    public static class Helper {
        public static String desc(Box b) { return KIND + ":" + b.width() + "x" + b.height(); }
    }
    public enum State { NORMAL, BIG }
    public record Point(int x, int y) {}

    public static void main(String[] args) {
        Box b = new Box(3, 4);
        System.out.println("area=" + b.area()); // 12
        System.out.println(b);                  // Box(3x4)
        System.out.println(Box.square(5));      // Box(5x5)
        System.out.println(Box.Helper.desc(b)); // RECT:3x4
        System.out.println(Box.KIND);           // RECT
    }
}
```

## 12-6. シールクラス

### ページ 24：シールクラス（概要とルール）

シールクラスはJava17から正式導入され、クラスの継承先やインタフェースの継承/実装先を限定できる。
構文: アクセス修飾子 sealed class/interface クラス名 permits 継承を許可するクラス名 { }
継承が許可されるサブクラスの注意点:
- シールクラスと同一パッケージ（または同一の名前付きモジュール）に配置する。
- シールクラスを直接のスーパークラスとして継承する。
- サブクラスは final（継承禁止・インタフェースは不可）、sealed（さらにpermitsで限定）、non-sealed（シールクラスではない通常クラス化）のいずれかを必ず指定する。

### ページ 25：シールクラスを用いたファイル分割

public sealed class Vehicle permits Bike, Car {} を定義し、final class Bike extends Vehicle、non-sealed class Car extends Vehicle、さらにCarを継承するclass Sedan extends Car を定義した例。サブクラスを同一ファイル内に記述する場合はpermitsを省略可能。

```
// Vehicle.java
public sealed class Vehicle permits Bike, Car { }
// Bike.java
public final class Bike extends Vehicle {
    public String info() { return "Bike"; }
}
// Car.java
public non-sealed class Car extends Vehicle {
    public String info() { return "Car"; }
}
// さらに継承（OK : Car は non-sealed）
class Sedan extends Car {
    @Override public String info() { return "Sedan"; }
}
```

### ページ 26：シールクラス（コンパイルエラーの例）

サブクラスは常に final / sealed / non-sealed のいずれかをつけていないとコンパイルエラーとなる。

```
sealed class A permits B {}
class B extends A {} // コンパイルエラー
```

## 12-7. privateメソッド

### ページ 27：インタフェースのprivateメソッド

JavaSE 9からインタフェース内でprivateメソッドを宣言できるようになった。複数のデフォルトメソッドやstaticメソッドの重複実装を共通化できる。
構文: private [static] 戻り値型 メソッド名 (引数リスト) { 処理内容 }
- 明示的にprivateを指定し、必ず処理内容を記述する。
- ① privateメソッド: デフォルトメソッドからのアクセスが可能。
- ② private staticメソッド: staticメソッドまたはデフォルトメソッドからのアクセスが可能。

```
private void a() {}
```

```
private static void b() {}
```

### ページ 28：privateメソッドの実装例

Loggerインタフェース内のdefaultメソッド info() と warn() の共通処理を private void log(String level, String msg) にまとめた例。外部や実装クラスから直接 lg.log(...) を呼ぶとコンパイルエラー。

```
interface Logger {
    default void info(String msg) { log("INFO", msg); }
    default void warn(String msg) { log("WARN", msg); }
    private void log(String level, String msg) { // インタフェース内の共通処理実装
        System.out.println(level + ": " + msg);
    }
}
class ConsoleLogger implements Logger {}

public class DemoPrivate {
    public static void main(String[] args) {
        Logger lg = new ConsoleLogger();
        lg.info("OK"); // 出力結果 INFO: OK
        // lg.log("DEBUG", "x"); // private は外部から見えないため、コンパイルエラー
    }
}
```

