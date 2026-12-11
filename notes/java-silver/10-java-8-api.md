# 📘 Java Silver 対策講座 / 10. Java 8 のAPI 勉強ノート

> [📄 完全テキスト](../../text/java-silver/10-java-8-api.md) ｜ [📝 確認問題](../../quiz/java-silver-quiz.md) ｜ [第10回まとめ](../by-lesson/lesson-10.md)

## ✅ 学習成果チェックリスト（シラバス）

- [ ] LocalDate、LocalTime、LocalDatetimeの利用方法を把握していること。
- [ ] クラスパスとモジュールパスの違いを説明できること。
- [ ] Java11の追加内容理解
- [ ] Java17の追加内容理解

## 📌 単元要約

Java 8で導入された日時API（java.timeパッケージ）の基本を学ぶ単元です。従来のCalendarクラスの課題（計算のしづらさ・スレッドセーフでない点）を解消するLocalDate・LocalTime・LocalDateTimeの生成方法（of/now/parse）、不変オブジェクトとしての性質（plus/with系は新しいコピーを返す）、不正値指定時の実行時エラー、ナノ秒まで比較するequals()の注意点を解説しています。

## 📝 要点サマリー

- java.timeパッケージはJDK 8で追加されたスレッドセーフな日時API（LocalDate, LocalTime, LocalDateTime, Period, Duration等）
- DateTimeFormatterはjava.time.formatパッケージに所属する
- LocalDate / LocalTime / LocalDateTimeはnewで直接インスタンス化するとコンパイルエラーになり、of() / now() / parse()などのstaticメソッドで取得する
- 0月・13月・32日・24時・65分など不自然な数値をof()に指定すると実行時エラー（DateTimeException）になる
- いずれもStringと同様に不変（イミュータブル）オブジェクトであり、plusOOO()やwithOOO()を呼んでも元のインスタンスは変更されず新しいコピーを返す
- LocalTimeやLocalDateTimeのequals()はナノ秒単位まで一致しないとfalseになる
- LocalDate.until()は日付ベースの期間を表すPeriodオブジェクトを返す

## 💻 重要コマンド・コード例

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

## 📖 重要用語の解説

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

## ✍️ 自分のメモ

> ここに分からなかった点・覚えたいことを書く
