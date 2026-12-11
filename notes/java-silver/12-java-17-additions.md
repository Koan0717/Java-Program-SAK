# 📘 Java Silver 対策講座 / 12. Java 17 追加内容 勉強ノート

> [📄 完全テキスト](../../text/java-silver/12-java-17-additions.md) ｜ [📝 確認問題](../../quiz/java-silver-quiz.md) ｜ [第10回まとめ](../by-lesson/lesson-10.md)

## ✅ 学習成果チェックリスト（シラバス）

- [ ] LocalDate、LocalTime、LocalDatetimeの利用方法を把握していること。
- [ ] クラスパスとモジュールパスの違いを説明できること。
- [ ] Java11の追加内容理解
- [ ] Java17の追加内容理解

## 📌 単元要約

Java SE 17試験で追加された6つの重要文法（switch式、テキストブロック、instanceofのパターンマッチング、レコードクラス、シールクラス、インタフェースのprivateメソッド）を網羅的に学ぶ単元です。各構文のコンパイルエラー条件（switch式のdefault必須・yield、テキストブロックの開始直後改行、コンパクトコンストラクタでのthis禁止、シールクラスサブクラスの修飾子必須など）を重点的に整理しています。

## 📝 要点サマリー

- switch式は -> ラベルで暗黙のbreakとなり、値を返すためdefaultが必須。ブロック内で複数処理する場合は yield で値を返す（nullはdefaultで拾えずNullPointerException）
- テキストブロック（"""）は開始直後に文字列を書くとコンパイルエラー。終了"""の位置で末尾改行の有無と共通インデント基準が決まり、行末\で行連結、\sで末尾空白を明示できる
- instanceofパターンマッチング（obj instanceof String s）はtrue時のみパターン変数sが初期化され、&&の右側や否定+return後のスコープで使用可能（常にマッチする比較はコンパイルエラー）
- レコードクラス（record）はjava.lang.Recordを継承したfinalクラスで、private finalフィールド・同名publicアクセサ・標準コンストラクタ・equals/hashCode/toStringが自動生成される
- コンパクトコンストラクタは引数リストを省略して仮引数を書き換え可能だが、this.フィールドへの直接代入はコンパイルエラーになり、標準コンストラクタとの併用も不可
- シールクラス（sealed ... permits ...）のサブクラスは同一パッケージ/モジュールに配置し、final・sealed・non-sealedのいずれかを必ず指定する
- インタフェースのprivateメソッドはdefault/staticメソッドの共通処理に使い、外部や実装クラスから直接呼び出すとコンパイルエラー

## 💻 重要コマンド・コード例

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

## 📖 重要用語の解説

| 用語 | 意味・解説 |
|---|---|
| switch式 / -> / yield | 値を返せるswitch構文。->で暗黙break、default必須、ブロック内から値を返す際はyieldを使用。 |
| テキストブロック (""") | Java 15導入の複数行文字列リテラル。開始"""直後は改行必須。行末\で行連結、\sで末尾スペース保持。 |
| パターンマッチング (instanceof) | Java 16導入。obj instanceof String s のように型判定と変数へのキャスト代入を同時に行う構文。 |
| レコードクラス (record) | Java 16導入のイミュータブルデータ保持用finalクラス。java.lang.Recordを継承しアクセサ等を自動生成。 |
| コンパクトコンストラクタ | レコードクラス専用の引数リスト省略コンストラクタ。仮引数の検証・加工を行い、this.への直接代入は不可。 |
| シールクラス (sealed / permits / non-sealed) | Java 17導入の継承先限定機能。サブクラスには final / sealed / non-sealed のいずれかの指定が必須。 |
| インタフェースのprivateメソッド | Java 9導入。インタフェース内のdefault/staticメソッド間で共通処理をまとめるための非公開メソッド。 |

## ✍️ 自分のメモ

> ここに分からなかった点・覚えたいことを書く
