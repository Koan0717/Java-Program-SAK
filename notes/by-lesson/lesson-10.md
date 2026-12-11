# 📗 第10回：[Java Silver] Java8のAPI Java11追加内容 Java17追加内容 まとめノート

> [📚 総合目次](../../README.md) ｜ [📝 第10回 確認問題](../../quiz/by-lesson/lesson-10-quiz.md)

## ✅ この回の学習成果チェックリスト

- [ ] LocalDate、LocalTime、LocalDatetimeの利用方法を把握していること。
- [ ] クラスパスとモジュールパスの違いを説明できること。
- [ ] Java11の追加内容理解
- [ ] Java17の追加内容理解

## 📘 Java Silver 対策講座 / 10. Java 8 のAPI

> [📄 完全テキスト](../../text/java-silver/10-java-8-api.md) ｜ [📘 単元別ノート](../java-silver/10-java-8-api.md)

### 📌 単元要約

Java 8で導入された日時API（java.timeパッケージ）の基本を学ぶ単元です。従来のCalendarクラスの課題（計算のしづらさ・スレッドセーフでない点）を解消するLocalDate・LocalTime・LocalDateTimeの生成方法（of/now/parse）、不変オブジェクトとしての性質（plus/with系は新しいコピーを返す）、不正値指定時の実行時エラー、ナノ秒まで比較するequals()の注意点を解説しています。

### 📝 要点サマリー

- java.timeパッケージはJDK 8で追加されたスレッドセーフな日時API（LocalDate, LocalTime, LocalDateTime, Period, Duration等）
- DateTimeFormatterはjava.time.formatパッケージに所属する
- LocalDate / LocalTime / LocalDateTimeはnewで直接インスタンス化するとコンパイルエラーになり、of() / now() / parse()などのstaticメソッドで取得する
- 0月・13月・32日・24時・65分など不自然な数値をof()に指定すると実行時エラー（DateTimeException）になる
- いずれもStringと同様に不変（イミュータブル）オブジェクトであり、plusOOO()やwithOOO()を呼んでも元のインスタンスは変更されず新しいコピーを返す
- LocalTimeやLocalDateTimeのequals()はナノ秒単位まで一致しないとfalseになる
- LocalDate.until()は日付ベースの期間を表すPeriodオブジェクトを返す

### 💻 重要コマンド・コード例

**ページ5（LocalTimeクラスメソッドの使用例（前半））**

```
import java.time.LocalTime;

public class Sample9_2 {
    public static void main(String[] args) {
        // LocalTimeクラスはnewを利用して直接インスタンス化することができない
        // LocalTime time = new LocalTime(12, 34, 56, 78); //コンパイルエラー

        // LocalTime.ofメソッドを利用して指定した時刻を保持するインスタンスを取得
        LocalTime time = LocalTime.of(12, 34, 56, 78);
        // LocalTime time = LocalTime.of(24, 1, 2, 3); //実行時エラー
        System.out.println("time             : " + time);

        // 10時間後を表すインスタンス
        System.out.println("time.plusHours(10) : " + time.plusHours(10));
        // plusHoursメソッドを使用してもtimeのインスタンスが表す時刻は変わらない
        System.out.println("time             : " + time);

        System.out.println("-------------------------");
```

**ページ6（LocalTimeクラスメソッドの使用例（後半））**

```
// nowメソッドを使用して今の時刻を保持したインスタンスを取得
        LocalTime now = LocalTime.now();
        System.out.println("現在時刻         : " + now);
            // 取得した時刻が時:分:秒.ナノ秒で表示される

        LocalTime afterOneHour = now.plusHours(1);
        System.out.println("1時間後の時刻 : " + afterOneHour);
        // withNanoメソッドを使用して対象の時刻のナノ秒を0に設定
        LocalTime nano0 = now.withNano(0);
        System.out.println("現在時刻         : " + nano0);

        // ナノ秒まで一致しないと異なる時刻と判断される
        System.out.println("now.equals(nano0)            : " + now.equals(nano0));
        // ナノ秒まで一致していれば同じ時刻と判断される
        System.out.println("now.withNano(0).equals(nano0) : " + now.withNano(0).equals(nano0));
    }
}
```

**ページ9（LocalDateクラスメソッドの使用例（前半））**

```
import java.time.LocalDate;
import java.time.Period;

public class Sample9_1 {
    public static void main(String[] args) {
        // LocalDateクラスはnewを利用して直接インスタンス化することができない
        // LocalDate date = new LocalDate(2016, 12, 31); //コンパイルエラー

        // LocalDate.ofメソッドを利用して指定した日付を保持するインスタンスを取得
        LocalDate date = LocalDate.of(2016, 12, 31);
        System.out.println("date            : " + date); // 2016-12-31
        System.out.println("date.plusDays(1) : " + date.plusDays(1)); // 2017-01-01

        // plusDaysメソッドを使用してもdateのインスタンスが表す日付は変わらない
        System.out.println("date            : " + date); // 2016-12-31

        System.out.println("-------------------------");
```

**ページ10（LocalDateクラスメソッドの使用例（後半・実行結果と解説））**

```
// nowメソッドを使用して今日の日付を保持したインスタンスを取得
        LocalDate now = LocalDate.now();
        System.out.println("今日の日付      : " + now); // 今日の日付がYYYY-MM-DDで表示される
        LocalDate tomorrow = now.plusDays(1);
        System.out.println("明日の日付      : " + tomorrow);

        // Periodを使用して対象の日付までの日数を取得
        Period p = now.until(tomorrow);
        // System.out.println(p); // P1Dと表示される
        System.out.println(p.getDays());
    }
}
```

**ページ14（LocalDateTimeクラスメソッドの使用例（前半））**

```
import java.time.LocalDateTime;

public class Sample9_3 {
    public static void main(String[] args) {
        // LocalDateTimeクラスはnewを利用して直接インスタンス化することができない
        // コンパイルエラー
        // LocalDateTime dateTime = new LocalDateTime(2016, 10, 31, 12, 34, 56, 78);

        // LocalDateTime.ofメソッドを利用して指定した日付/時刻を保持するインスタンスを取得
        LocalDateTime dateTime = LocalDateTime.of(2016, 10, 31, 12, 34, 56, 78);

        // 13月は無いので実行時エラー
        // LocalDateTime dateTime = LocalDateTime.of(2016, 13, 31, 25, 34, 56, 78);

        // 年-月-日T時:分:秒.ナノ秒で表示される
        System.out.println("dateTime             : " + dateTime);

        // 10時間後の日付/時刻を表すインスタンスを表示
        System.out.println("dateTime.plusHours(10) : " + dateTime.plusHours(10));
```

**ページ15（LocalDateTimeクラスメソッドの使用例（後半））**

```
// 1年後の日付/時刻を表すインスタンス
        System.out.println("dateTime.plusYears(1) : " + dateTime.plusYears(1));

        // plusDaysメソッドやplusYearsメソッドを使用しても
        // dateTimeのインスタンスが表す日付/時刻は変わらない
        System.out.println("dateTime             : " + dateTime);

        System.out.println("-------------------------");

        // nowメソッドを使用して今の日付/時刻を保持したインスタンスを取得
        LocalDateTime now = LocalDateTime.now();
        System.out.println("現在の日付/時刻      : " + now);

        // 日付時刻がナノ秒まで一致していないと違う時刻と判断される
        System.out.println("now.equals(now.withNano(0)) : " + now.equals(now.withNano(0)));
    }
}
```

### 📖 重要用語の解説

| 用語 | 意味・解説 |
|---|---|
| java.timeパッケージ | JDK 8で導入された日付・時刻を扱うスレッドセーフなAPI群をまとめたパッケージ。 |
| LocalDate | ISO-8601暦体系のタイムゾーンのない日付（例: 2016-12-31）を表す不変クラス。 |
| LocalTime | ISO-8601暦体系のタイムゾーンのない時刻（ナノ秒精度、例: 12:34:56）を表す不変クラス。 |
| LocalDateTime | ISO-8601暦体系のタイムゾーンのない日付と時刻（例: 2016-10-31T12:34:56）を表す不変クラス。 |
| Period / Duration | Periodは日付ベースの期間（2年3か月と4日など）、Durationは時間ベースの量（34.5秒など）を表すクラス。 |
| DateTimeFormatter | 日付と時刻の書式設定・解析を行うクラス。java.time.formatパッケージに所属する。 |
| of() / now() / parse() | LocalDate/LocalTime/LocalDateTimeのインスタンスを生成するstaticファクトリメソッド群。 |
| plusOOO() / withOOO() | 日時を加算（plus）または特定フィールドを変更（with）した新しいコピーを返すメソッド群。元のオブジェクトは不変。 |

### ✍️ 自分のメモ

> ここに分からなかった点・覚えたいことを書く

## 📘 Java Silver 対策講座 / 11. Java 11 追加内容

> [📄 完全テキスト](../../text/java-silver/11-java-11-additions.md) ｜ [📘 単元別ノート](../java-silver/11-java-11-additions.md)

### 📌 単元要約

Java SE 11試験で追加された4つの重要トピック（可変長引数、ローカル変数の型推論var、クラスパスと単一ファイル実行、モジュール・システム）を学ぶ単元です。varの使用可否ルールや、module-info.javaのrequires/exports、名前付き・自動・無名モジュールの違い、jdepsや--module-path/-mなどのコマンドオプションを整理しています。

### 📝 要点サマリー

- 可変長引数（データ型... 変数名）はメソッド内で配列として扱われ、1メソッドに1つまで・必ず引数の最後に記述する
- var（ローカル変数型推論）は初期化が必須で、null初期化・メンバ変数・メソッド引数/戻り値・catchブロックでは使用不可（final varは可、var finalは不可）
- java -cp / -classpath でクラス検索先を指定でき、Java 11からは java ファイル名.java でコンパイルせず先頭クラスのmainを実行可能
- モジュールはパッケージをさらにグループ化する仕組みで、module-info.java に requires（依存モジュール）と exports（公開パッケージ）を記述する
- すべてのモジュールは requires java.base; を暗黙的に行っている
- モジュールの3種類は「名前付きモジュール（module-infoあり・モジュールパス）」「自動モジュール（module-infoなし・モジュールパス）」「無名モジュール（module-infoなし・クラスパス）」
- モジュール関連コマンド：jdeps（依存関係調査）、-p/--module-path、-m/--module（モジュール名/完全修飾クラス名）、--describe-module、--show-module-resolution

### 💻 重要コマンド・コード例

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

### 📖 重要用語の解説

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

### ✍️ 自分のメモ

> ここに分からなかった点・覚えたいことを書く

## 📘 Java Silver 対策講座 / 12. Java 17 追加内容

> [📄 完全テキスト](../../text/java-silver/12-java-17-additions.md) ｜ [📘 単元別ノート](../java-silver/12-java-17-additions.md)

### 📌 単元要約

Java SE 17試験で追加された6つの重要文法（switch式、テキストブロック、instanceofのパターンマッチング、レコードクラス、シールクラス、インタフェースのprivateメソッド）を網羅的に学ぶ単元です。各構文のコンパイルエラー条件（switch式のdefault必須・yield、テキストブロックの開始直後改行、コンパクトコンストラクタでのthis禁止、シールクラスサブクラスの修飾子必須など）を重点的に整理しています。

### 📝 要点サマリー

- switch式は -> ラベルで暗黙のbreakとなり、値を返すためdefaultが必須。ブロック内で複数処理する場合は yield で値を返す（nullはdefaultで拾えずNullPointerException）
- テキストブロック（"""）は開始直後に文字列を書くとコンパイルエラー。終了"""の位置で末尾改行の有無と共通インデント基準が決まり、行末\で行連結、\sで末尾空白を明示できる
- instanceofパターンマッチング（obj instanceof String s）はtrue時のみパターン変数sが初期化され、&&の右側や否定+return後のスコープで使用可能（常にマッチする比較はコンパイルエラー）
- レコードクラス（record）はjava.lang.Recordを継承したfinalクラスで、private finalフィールド・同名publicアクセサ・標準コンストラクタ・equals/hashCode/toStringが自動生成される
- コンパクトコンストラクタは引数リストを省略して仮引数を書き換え可能だが、this.フィールドへの直接代入はコンパイルエラーになり、標準コンストラクタとの併用も不可
- シールクラス（sealed ... permits ...）のサブクラスは同一パッケージ/モジュールに配置し、final・sealed・non-sealedのいずれかを必ず指定する
- インタフェースのprivateメソッドはdefault/staticメソッドの共通処理に使い、外部や実装クラスから直接呼び出すとコンパイルエラー

### 💻 重要コマンド・コード例

**ページ2（矢印演算子を用いたswitchラベル）**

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

**ページ4（switch式による変数への代入の例①）**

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

**ページ5（switch式による変数への代入の例②（ブロック＋yield））**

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

**ページ6（switch式にnullを渡した場合の例）**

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

**ページ8（従来の文字列とテキストブロックの比較）**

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

**ページ9（テキストブロックの使用例①（末尾改行の有無））**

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

**ページ10（テキストブロックの使用例②（インデントの基準位置））**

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

**ページ11（テキストブロックの使用例③（行連結\と末尾空白\s））**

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

**ページ13（従来のinstanceofとJava16以降の比較）**

```
// 従来のinstanceofの使用例
Object obj = "hello";
if (obj instanceof String) {
    String s = (String) obj; // 明示的なキャストが必要
    System.out.println(s.toUpperCase());
}
```

**ページ13（従来のinstanceofとJava16以降の比較）**

```
// Java16以降のinstanceofの使用例
Object obj = "hello";
if (obj instanceof String s) { // 判定と同時に s へ代入
    System.out.println(s.toUpperCase()); // キャスト不要で安全
}
```

**ページ14（instanceofと&&・nullの使用例）**

```
Object obj = "alpha";
if (obj instanceof String s && s.length() >= 5) { // 左で代入→右でその s を使用
    System.out.println(s.substring(0, 5)); // alpha
}
```

**ページ14（instanceofと&&・nullの使用例）**

```
Object obj = null;
System.out.println(obj instanceof String); // false
```

**ページ15（instanceofのスコープ①（ifブロック内のみ有効））**

```
Object obj = "hi";
if (obj instanceof String s) { // true のブロック内だけで s が有効
    System.out.println(s.toUpperCase()); // 出力結果 "HI"
}
// System.out.println(s); // ここでは s は使えない（コンパイルエラー）
```

**ページ16（instanceofのスコープ②（ifブロック外で有効・常にマッチする比較））**

```
Object obj = "hello";
if (!(obj instanceof String s)) { // ここが true なら戻る（s は未定義のまま）
    return;
}
System.out.println(s.length()); // 5（ここでは s が使える）
```

**ページ16（instanceofのスコープ②（ifブロック外で有効・常にマッチする比較））**

```
if (obj instanceof Object s) {} // 常にマッチする比較はコンパイルエラー
```

**ページ18（レコードクラスの宣言と生成イメージ）**

```
public record Item(int id) {}
```

**ページ19（レコードクラスのコンストラクタ（標準コンストラクタ））**

```
public record Person(String name, int age) {
    public Person(String name, int age) {
        this.name = name.trim(); // 明示代入が必要
        this.age = age;
    }
}
```

**ページ20（レコードクラスのコンストラクタ（コンパクトコンストラクタ））**

```
public record Person(String name, int age) {
    public Person { // 引数リストを省略（暗黙に name, age が渡ってくる）
        name = Objects.requireNonNull(name).trim(); // 仮引数を書き換える
        if (age < 0) age = 0;
        // this.name = name; // 記述不要（コンパイルエラー）
    }
}
```

**ページ21（レコードクラスのメンバ①）**

```
public record Box(int width, int height) {
    public static final String KIND;
    static { KIND = "RECT"; }
    public int area() { return width * height; }
```

**ページ22（レコードクラスのメンバ②（staticメソッド・アクセサ/equals等のオーバーライド））**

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

**ページ23（レコードクラスのメンバ③（ネスト型とmainでの利用例））**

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

**ページ25（シールクラスを用いたファイル分割）**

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

**ページ26（シールクラス（コンパイルエラーの例））**

```
sealed class A permits B {}
class B extends A {} // コンパイルエラー
```

**ページ27（インタフェースのprivateメソッド）**

```
private void a() {}
```

**ページ27（インタフェースのprivateメソッド）**

```
private static void b() {}
```

**ページ28（privateメソッドの実装例）**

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

### 📖 重要用語の解説

| 用語 | 意味・解説 |
|---|---|
| switch式 / -> / yield | 値を返せるswitch構文。->で暗黙break、default必須、ブロック内から値を返す際はyieldを使用。 |
| テキストブロック (""") | Java 15導入の複数行文字列リテラル。開始"""直後は改行必須。行末\で行連結、\sで末尾スペース保持。 |
| パターンマッチング (instanceof) | Java 16導入。obj instanceof String s のように型判定と変数へのキャスト代入を同時に行う構文。 |
| レコードクラス (record) | Java 16導入のイミュータブルデータ保持用finalクラス。java.lang.Recordを継承しアクセサ等を自動生成。 |
| コンパクトコンストラクタ | レコードクラス専用の引数リスト省略コンストラクタ。仮引数の検証・加工を行い、this.への直接代入は不可。 |
| シールクラス (sealed / permits / non-sealed) | Java 17導入の継承先限定機能。サブクラスには final / sealed / non-sealed のいずれかの指定が必須。 |
| インタフェースのprivateメソッド | Java 9導入。インタフェース内のdefault/staticメソッド間で共通処理をまとめるための非公開メソッド。 |

### ✍️ 自分のメモ

> ここに分からなかった点・覚えたいことを書く
