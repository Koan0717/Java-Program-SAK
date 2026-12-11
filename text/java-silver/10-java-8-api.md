# Java Silver 対策講座 / 10. Java 8 のAPI

- **教科書**: Java Silver 対策講座
- **シラバス区分**: JavaSilver対策講座
- **対応回次**: 第10回
- **ページ数**: 17 ページ
- **取得日時**: 2026-12-10T07:29:28.642Z
- **URL**: https://app.bookns.jp/
- **学習リンク**: [📘 単元勉強ノート](../../notes/java-silver/10-java-8-api.md) ｜ [📝 確認問題](../../quiz/java-silver-quiz.md)

## 📌 単元の概要

Java 8で導入された日時API（java.timeパッケージ）の基本を学ぶ単元です。従来のCalendarクラスの課題（計算のしづらさ・スレッドセーフでない点）を解消するLocalDate・LocalTime・LocalDateTimeの生成方法（of/now/parse）、不変オブジェクトとしての性質（plus/with系は新しいコピーを返す）、不正値指定時の実行時エラー、ナノ秒まで比較するequals()の注意点を解説しています。

## 📑 節一覧

1. **10-1. ポイント**（p.1 / 1枚）
2. **10-2. Java.timeパッケージ**（p.2 / 1枚）
3. **10-3. LocalTimeクラス**（p.3〜7 / 5枚）
4. **10-4. LocalDateクラス**（p.8〜10 / 3枚）
5. **10-5. LocalDateTimeクラス**（p.11〜16 / 6枚）
6. **10-6. まとめ**（p.17 / 1枚）

---

## 10-1. ポイント

### ページ 1：第9章 Java 8 の API - ポイント

第9章では、Java 8 で新しく追加されたAPIについて学びます。
APIとは Application Programming Interface の略で、javaのプログラミングをするうえで便利なクラスやメソッドがまとまっているものです。この章では日付や時刻を扱うためのAPIについて学びます。

ポイント!!
- java.timeパッケージ
- LocalDateクラス
- LocalTimeクラス
- LocalDateTimeクラス

## 10-2. Java.timeパッケージ

### ページ 2：java.timeパッケージ

java.timeパッケージはJDK 8 で追加されたパッケージで日付や時刻を扱うAPIがまとめられています。
今まで、java.util.Calendarクラスなどを利用して日付や時刻を扱うことができましたが、Calendarクラスでは日時の足し算などの処理がしづらかったり、マルチスレッド環境ではスレッドセーフではなかったりという問題がありました。そこでJDK 8 では新たにjava.timeパッケージが追加されました。

java.timeパッケージに所属するクラス(一部):
- LocalDate: ISO-8601暦体系のタイムゾーンのない日付、2007-12-03など。
- LocalTime: ISO-8601暦体系における、タイムゾーンのない時間(10:15:30など)。
- LocalDateTime: ISO-8601暦体系のタイムゾーンのない日付/時間、2007-12-03T10:15:30など。
- Period: ISO-8601暦体系における日付ベースの時間の量(「2年3か月と4日」など)。
- Duration: 時間ベースの時間(「34.5秒」など)。

このほか、日付と時刻の解析を行う java.time.format.DateTimeFormatterクラスなどもあります。DateTimeFormatterクラスは java.time.formatパッケージに所属するので注意してください。

LocalDateクラス、LocalTimeクラス、LocalDateTimeクラスは、JDK 8 で追加されたクラスで、いずれもjava.timeパッケージに属しています。LocalDateクラスは日付、LocalTimeクラスは時間、LocalDateTimeクラスは日付と時間を扱うクラスです。java.util.Localeクラスとは全く異なるクラスなので注意してください。

## 10-3. LocalTimeクラス

### ページ 3：LocalTimeクラス（概要と主要メソッド1）

LocalTimeクラスは、JDK 8 で追加された時間を扱うクラスです。ISO-8601暦体系のタイムゾーンのない時間を扱います(例：12:10:20など)。LocalTimeは、時間を表す不変の日付/時間オブジェクトです。時間は、ナノ秒の精度まで表されます。

LocalTimeクラスのメソッドの一部:
- String format(DateTimeFormatter formatter): 指定されたフォーマッタを使用してこの時間を書式設定します。
- static LocalTime from(TemporalAccessor temporal): 時間的オブジェクトからLocalTimeのインスタンスを取得します。
- static LocalTime now(): デフォルトのタイムゾーンのシステム・クロックから現在の時間を取得します。
- static LocalTime of(int hour, int minute, int second, int nanoOfSecond): 時、分、秒、およびナノ秒からLocalTimeのインスタンスを取得します。
- static LocalTime of(int hour, int minute, int second): 時、分、および秒からLocalTimeのインスタンスを取得します。
- static LocalTime of(int hour, int minute): 時と分からLocalTimeのインスタンスを取得します。
- static LocalTime parse(CharSequence text): 10:15などのテキスト文字列からLocalTimeのインスタンスを取得します。
- static LocalTime parse(CharSequence text, DateTimeFormatter formatter): 特定のフォーマッタを使用して、テキスト文字列からLocalTimeのインスタンスを取得します。
- long until(Temporal endExclusive, TemporalUnit unit): もう一方の時間までの時間量を指定された単位で計算します。

### ページ 4：LocalTimeクラス（主要メソッド2と不変性）

LocalTimeクラスのメソッドの一部(続き):
- LocalTime plus(TemporalAmount amountToAdd): この時刻のコピーに指定された時間を追加したものを返します。
- LocalTime plusHours(long hoursToAdd): 指定された時間数を加算して、このLocalTimeのコピーを返します。
- LocalTime plusMinutes(long minutesToAdd): 指定された分数を加算して、このLocalTimeのコピーを返します。
- LocalTime plusSeconds(long secondstoAdd): 指定された秒数を加算して、このLocalTimeのコピーを返します。
- LocalTime plusNanos(long nanosToAdd): 指定されたナノ秒数を加算して、このLocalTimeのコピーを返します。
- LocalTime with(TemporalField field, long newValue): 指定されたフィールドを新しい値に設定して、この時間のコピーを返します。
- LocalTime withHour(int hour): 時の値を変更して、このLocalTimeのコピーを返します。
- LocalTime withMinute(int minute): 分の値を変更して、このLocalTimeのコピーを返します。
- LocalTime withSecond(int second): 秒の値を変更して、このLocalTimeのコピーを返します。
- LocalTime withNano(int nanoOfSecond): ナノ秒の値を変更して、このLocalTimeのコピーを返します。

LocalTimeクラスのオブジェクトを取得するにはnewを用いてインスタンス化するのではなく、LocalTime.of()メソッドを使用します。このメソッドは引数に時間、分(必要に応じて秒、ナノ秒)を指定します。時間は24時間表記です。不自然な数値を指定すると実行時エラーになります。65分や24時、-30秒といった指定はできません。
また、LocalTimeクラスのオブジェクトは不変です。plusOOO()メソッドやwithOOO()メソッドを使用すると、指定した時刻を示すLocalTimeオブジェクトを返しますが、もとのオブジェクトが保持する日付に変更はありません。

### ページ 5：LocalTimeクラスメソッドの使用例（前半）

Sample9_2（1〜19行目）: LocalTimeはnewで直接インスタンス化できず（コンパイルエラー）、LocalTime.of()で取得する。24時などの不正値は実行時エラーとなる。plusHours(10)を呼んでも元のtimeインスタンスの時刻は変わらない。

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

### ページ 6：LocalTimeクラスメソッドの使用例（後半）

Sample9_2（20〜38行目）: LocalTime.now()で現在時刻（時:分:秒.ナノ秒）を取得し、plusHours(1)やwithNano(0)で操作する。equals()はナノ秒まで一致しないとfalseになる。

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

### ページ 7：LocalTimeクラス（実行結果と解説）

実行結果:
time             : 12:34:56.000000078
time.plusHours(10) : 22:34:56.000000078
time             : 12:34:56.000000078
-------------------------
現在時刻         : 16:08:46.594
1時間後の時刻 : 17:08:46.594
現在時刻         : 16:08:46
now.equals(nano0)            : false
now.withNano(0).equals(nano0) : true

LocalTimeクラスのオブジェクトを取得するにはnewを用いてインスタンス化するのではなく、LocalTime.of()メソッドを使用します。LocalTime.ofメソッドはオーバーロードされており、時、分、秒、ナノ秒の4つすべてを指定するもののほかにも、時、分、秒の3つを指定するものや、時、分の2つを指定するものもあります。また、例えば24時や63分といった、時刻としては不自然な数値を指定すると実行時エラーになります。
LocalTimeクラスのオブジェクトもStringクラスのオブジェクト同様不変です。plusHours()メソッドを使用すると指定時間後の時刻を示すオブジェクトを返しますが、もとのオブジェクトが保持する時刻に変更はありません。
LocalTimeクラスのequalsメソッドはLocalTimeクラスのオブジェクトが保持する時刻が一致しているかどうかをナノ秒まで調べます。そのため、ナノ秒が違っている場合falseとなるので、equalsメソッドで時刻の比較を行う場合は注意が必要です。

## 10-4. LocalDateクラス

### ページ 8：LocalDateクラス（概要と主要メソッド）

LocalDateクラスは、JDK 8 で追加された日付を扱うクラスです。ISO-8601暦体系のタイムゾーンのない日付を扱います(例：2016-12-31など)。LocalDateは、日付を表す不変の日付/時間オブジェクトです。他の日付フィールド(曜日、「年の週番号」など)にもアクセスできます。

LocalDateクラスのメソッドの一部:
- String format(DateTimeFormatter formatter): 指定されたフォーマッタを使用してこの日付を書式設定します。
- static LocalDate from(TemporalAccessor temporal): 時間的オブジェクトからLocalDateのインスタンスを取得します。
- static LocalDate now(): デフォルトのタイムゾーンのシステム・クロックから現在の日付を取得します。
- static LocalDate of(int year, int month, int dayOfMonth): 年、月、および日からLocalDateのインスタンスを取得します。
- static LocalDate of(int year, Month month, int dayOfMonth): 年、月、および日からLocalDateのインスタンスを取得します。
- static LocalDate parse(CharSequence text): 2007-12-03などのテキスト文字列からLocalDateのインスタンスを取得します。
- static LocalDate parse(CharSequence text, DateTimeFormatter formatter): 特定のフォーマッタを使用して、テキスト文字列からLocalDateのインスタンスを取得します。
- Period until(ChronoLocalDate endDateExclusive): この日付からもう一方の日付までの期間をPeriodとして計算します。
- LocalDate plus(TemporalAmount amountToAdd): 指定された量を加算した、この日付のコピーを返します。
- LocalDate plusDays(long daysToAdd): 指定された日数を加算した、このLocalDateのコピーを返します。
- LocalDate plusMonths(long monthsToAdd): 指定された月数を加算した、このLocalDateのコピーを返します。
- LocalDate plusWeeks(long weeksToAdd): 指定された週数を加算した、このLocalDateのコピーを返します。
- LocalDate plusYears(long yearsToAdd): 指定された年数を加算した、このLocalDateのコピーを返します。

### ページ 9：LocalDateクラスメソッドの使用例（前半）

Sample9_1（1〜19行目）: LocalDateもnewで直接インスタンス化できず（コンパイルエラー）、LocalDate.of(2016, 12, 31)で取得する。plusDays(1)を呼んでも元のdateオブジェクトの日付は変わらない。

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

### ページ 10：LocalDateクラスメソッドの使用例（後半・実行結果と解説）

Sample9_1（20〜32行目）と実行結果:
date : 2016-12-31 / date.plusDays(1) : 2017-01-01 / date : 2016-12-31 / 今日の日付 : 2016-10-28 / 明日の日付 : 2016-10-29 / 1

LocalDateクラスのオブジェクトを取得するにはnewを用いてインスタンス化するのではなく、LocalDate.of()メソッドを使用します。このメソッドは引数に年、月、日の3つを指定しますが、例えば0月や32日といった、日付としては不自然な数値を指定すると実行時エラーになります。
また、LocalDateクラスのオブジェクトは不変です。plusDays()メソッドを使用すると、指定日数後の日付を示すオブジェクトを返しますが、もとのオブジェクトが保持する日付に変更はありません。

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

## 10-5. LocalDateTimeクラス

### ページ 11：LocalDateTimeクラス（概要と主要メソッド1）

LocalDateTimeクラスは、JDK 8 で追加された日付／時間を扱うクラスです。ISO-8601暦体系のタイムゾーンのない日付／時間を扱います(例：2016-10-31T12:34:56など)。LocalDateTimeは、日付／時間を表す不変の日付/時間オブジェクトです。日付／時間は、ナノ秒の精度まで表されます。

LocalDateTimeクラスのメソッドの一部:
- String format(DateTimeFormatter formatter): 指定されたフォーマッタを使用してこの日付/時間を書式設定します。
- static LocalDateTime from(TemporalAccessor temporal): 時間的オブジェクトからLocalDateTimeのインスタンスを取得します。
- static LocalDateTime now(): デフォルトのタイムゾーンのシステム・クロックから現在の日付/時間を取得します。
- static LocalDateTime of(int year, int month, int dayOfMonth, int hour, int minute, int second, int nanoOfSecond): 年、月、日、時、分、秒、およびナノ秒からLocalDateTimeのインスタンスを取得します。
- static LocalDateTime of(int year, Month month, int dayOfMonth, int hour, int minute, int second, int nanoOfSecond)
- static LocalDateTime of(int year, int month, int dayOfMonth, int hour, int minute, int second): ナノ秒をゼロに設定して取得。
- static LocalDateTime of(int year, Month month, int dayOfMonth, int hour, int minute, int second)
- static LocalDateTime of(int year, int month, int dayOfMonth, int hour, int minute): 秒およびナノ秒をゼロに設定して取得。
- static LocalDateTime of(int year, Month month, int dayOfMonth, int hour, int minute)

### ページ 12：LocalDateTimeクラス（主要メソッド2）

LocalDateTimeクラスのメソッドの一部(続き):
- static LocalDateTime of(LocalDate date, LocalTime time): 日付と時間からLocalDateTimeのインスタンスを取得します。
- static LocalDateTime parse(CharSequence text): 2007-12-03T10:15:30などのテキスト文字列からLocalDateTimeのインスタンスを取得します。
- static LocalDateTime parse(CharSequence text, DateTimeFormatter formatter): 特定のフォーマッタを使用して、テキスト文字列からLocalDateTimeのインスタンスを取得します。
- long until(Temporal endExclusive, TemporalUnit unit): もう一方の日付/時間までの時間量を指定された単位で計算します。
- LocalDateTime plus(TemporalAmount amountToAdd): 指定された量を加算した、この日付/時間のコピーを返します。
- LocalDateTime plusYears / plusMonths / plusWeeks / plusDays / plusHours / plusMinutes / plusSeconds / plusNanos: それぞれ指定された単位を加算したLocalDateTimeのコピーを返します。

### ページ 13：LocalDateTimeクラス（主要メソッド3と特徴）

LocalDateTimeクラスのメソッドの一部(続き):
- LocalDateTime with(TemporalAdjuster adjuster): この日付/時間の調整済のコピーを返します。
- LocalDateTime with(TemporalField field, long newValue): 指定されたフィールドを新しい値に設定して、この日付/時間のコピーを返します。
- LocalDateTime withYear / withMonth / withDayOfYear / withDayOfMonth / withHour / withMinute / withSecond / withNano: 各フィールドの値を変更したLocalDateTimeのコピーを返します。

LocalDateTimeクラスのオブジェクトを取得するにはnewを用いてインスタンス化するのではなく、LocalDateTime.of()メソッドを使用します。このメソッドは引数に年、月、日、時、分(必要に応じて秒、ナノ秒)を指定します。時間は24時間表記です。不自然な数値を指定すると実行時エラーになります。13月や32日、65分や24時、-30秒といった指定はできません。
LocalDateTime.of()メソッドはLocalDateオブジェクトとLocalTimeオブジェクトを引数として日付と時刻を保持するLocalDateTimeオブジェクトを作成することもできます。
また、LocalDateTimeクラスのオブジェクトは不変です。plusOOO()メソッドやwithOOO()メソッドを使用すると、指定した時刻を示すLocalDateTimeオブジェクトを返しますが、もとのオブジェクトが保持する日付に変更はありません。

### ページ 14：LocalDateTimeクラスメソッドの使用例（前半）

Sample9_3（1〜19行目）: LocalDateTime.of()でインスタンスを生成（newはコンパイルエラー、13月など不正値は実行時エラー）。表示形式は「年-月-日T時:分:秒.ナノ秒」。plusHours(10)で10時間後のインスタンスを取得。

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

### ページ 15：LocalDateTimeクラスメソッドの使用例（後半）

Sample9_3（20〜36行目）: plusYears(1)でも元のdateTimeは不変。LocalDateTime.now()で現在日時を取得し、now.equals(now.withNano(0))でナノ秒単位の比較を確認する。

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

### ページ 16：LocalDateTimeクラス（実行結果と解説）

実行結果:
dateTime             : 2016-10-31T12:34:56.000000078
dateTime.plusHours(10) : 2016-10-31T22:34:56.000000078
dateTime.plusYears(1) : 2017-10-31T12:34:56.000000078
dateTime             : 2016-10-31T12:34:56.000000078
-------------------------
現在の日付/時刻      : 2016-12-07T19:17:53.142
now.equals(now.withNano(0)) : false

LocalDateTimeクラスのオブジェクトを取得するにはnewを用いてインスタンス化するのではなく、LocalDateTime.of()メソッドを使用します。LocalDateTime.ofメソッドはオーバーロードされており、年〜ナノ秒の7つ、年〜秒の6つ、年〜分の5つ、あるいはLocalDateオブジェクトとLocalTimeオブジェクトで指定するものがあります。不自然な数値を指定すると実行時エラーになります。
LocalDateTimeクラスのオブジェクトもStringクラスのオブジェクト同様不変です。plusHours()メソッドを使用すると指定時間後の時刻を示すオブジェクトを返しますが、もとのオブジェクトが保持する時刻に変更はありません。
LocalDateTimeクラスのequalsメソッドはナノ秒まで調べるため、ナノ秒が違っている場合falseとなります。

## 10-6. まとめ

### ページ 17：第9章のまとめ

- java.timeパッケージ － java 8 から導入された、日付や時刻を扱うパッケージ
- LocalDateクラス － java.timeパッケージ内の、日付を扱うクラス
- LocalTimeクラス － java.timeパッケージ内の、時刻を扱うクラス
- LocalDateTimeクラス － java.timeパッケージ内の、日付と時刻を扱うクラス

