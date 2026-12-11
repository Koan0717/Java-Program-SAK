# 10. Java 8 のAPI

- 書籍: Java Silver 対策講座
- シラバス: JavaSilver対策講座（第10回）
- スライド数: 17枚

## 要約

Java 8で導入された日時API（`java.time`パッケージ）の基本を学ぶ単元です。従来の`Calendar`クラスの課題を解消する`LocalDate`・`LocalTime`・`LocalDateTime`の生成方法（`of`/`now`/`parse`）、不変オブジェクトとしての性質（`plus`/`with`系は新しいコピーを返す）、不正値指定時の実行時エラー、ナノ秒まで比較する`equals()`の注意点を解説しています。

## セクション一覧

### 10-1. ポイント
- `java.time`パッケージ、`LocalDate`、`LocalTime`、`LocalDateTime`を学ぶ。

### 10-2. Java.timeパッケージ
- `LocalDate`（日付）、`LocalTime`（時刻）、`LocalDateTime`（日付/時刻）、`Period`（日付ベースの期間）、`Duration`（時間ベースの量）などが所属。
- `DateTimeFormatter`は`java.time.format`パッケージに所属。

### 10-3. LocalTimeクラス
- タイムゾーンのない不変の時刻オブジェクト（ナノ秒精度）。`new`はコンパイルエラー。`LocalTime.of()` / `now()` / `parse()`で生成。24時や65分などの不正値は実行時エラー。
- `plusHours()`や`withNano()`は新しいコピーを返し、元のインスタンスは不変。`equals()`はナノ秒まで比較する。

```java
LocalTime time = LocalTime.of(12, 34, 56, 78);
System.out.println("time.plusHours(10) : " + time.plusHours(10));
LocalTime now = LocalTime.now();
LocalTime nano0 = now.withNano(0);
System.out.println(now.equals(nano0)); // false
System.out.println(now.withNano(0).equals(nano0)); // true
```

### 10-4. LocalDateクラス
- タイムゾーンのない不変の日付オブジェクト（例: `2016-12-31`）。`LocalDate.of()` / `now()`で生成し、0月や32日などは実行時エラー。
- `until()`で`Period`オブジェクトを取得し、`p.getDays()`で日数差を取得できる。

```java
LocalDate date = LocalDate.of(2016, 12, 31);
System.out.println(date.plusDays(1)); // 2017-01-01
LocalDate now = LocalDate.now();
Period p = now.until(now.plusDays(1));
System.out.println(p.getDays()); // 1
```

### 10-5. LocalDateTimeクラス
- タイムゾーンのない不変の日付/時刻オブジェクト（例: `2016-10-31T12:34:56`）。
- `LocalDateTime.of()`は年〜ナノ秒の数値指定のほか、`of(LocalDate, LocalTime)`でも生成可能。不変であり、`equals()`はナノ秒まで比較する。

```java
LocalDateTime dateTime = LocalDateTime.of(2016, 10, 31, 12, 34, 56, 78);
System.out.println(dateTime.plusHours(10));
System.out.println(dateTime.plusYears(1));
```

### 10-6. まとめ
- `java.time`パッケージ：Java 8から導入された日付・時刻を扱うパッケージ
- `LocalDate`（日付）、`LocalTime`（時刻）、`LocalDateTime`（日付と時刻）
