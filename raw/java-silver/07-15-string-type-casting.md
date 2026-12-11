# 7-15. 文字列型のキャスト

## スライド 1: 文字列型のキャスト使用例（Sample6_16.java）
```java
class Sample6_16 {
    public static void main(String[] args) {
        String str1 = args[0];
        String str2 = args[1];

        int num1 = Integer.parseInt(str1);
        int num2 = Integer.parseInt(str2);

        // str1 + str2 をすると
        System.out.println("str1 + str2 : " + str1 + str2);
        // int型に型変換すると
        System.out.println("合計 ： " + (num1 + num2));
    }
}
```
コマンドライン引数で「10」「20」と入力します。

○ `Sample6_16.java`の実行結果
```text
str1 + str2 : 1020
合計 ： 30
```
