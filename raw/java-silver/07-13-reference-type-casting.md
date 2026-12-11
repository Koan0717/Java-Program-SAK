# 7-13. オブジェクト参照型のキャスト

## スライド 1: オブジェクト参照型のキャストと使用例（Sample6_15.java 前半）
### オブジェクト参照型のキャスト
暗黙的な型変換では、スーパークラスからオーバーライドしたメソッドは呼び出せましたが、サブクラス側で独自に定義したメソッドを呼び出せませんでした。これを意図的に型変換するには、**参照型のキャスト**を行う必要があります。

`(変換したい型) 変換元の変数;`

```java
interface Subject {
    public void japanese();
    public void history();
}
class BlueSchool implements Subject {
    public void japanese() {
        System.out.println("国語の授業");
    }
    public void history() {
        System.out.println("日本史の授業");
    }
    public void ensoku() {
        System.out.println("遠足");
    }
}
```

## スライド 2: オブジェクト参照型のキャスト使用例（Sample6_15.java 後半・実行結果）
```java
class Sample6_15 {
    public static void main(String[] args) {
        Subject s1 = new BlueSchool();
        s1.japanese();
        s1.history();
        // キャストします
        BlueSchool bs1 = (BlueSchool) s1;
        bs1.ensoku();
    }
}
```
○ `Sample6_15.java`の実行結果
```text
国語の授業
日本史の授業
遠足
```

## スライド 3: オブジェクト参照型のキャストの仕組み解説
[図解] `Subject`型変数 `s1` は、`BlueSchool` インスタンス内の「国語メソッド」「日本史メソッド」（`Subject`インタフェースに定義あり）は参照できるが、`BlueSchool` 独自の「遠足メソッド」には×印がついて参照できない構造図。

遠足メソッドは、`BlueSchool`クラスの独自メソッドのため`s1`の参照先には含まれていません。
このメソッドを利用するには、22行目のようにキャストを行います。キャストされた変数`bs1`では、`BlueSchool`クラスで定義されているメソッドのすべてを利用できるようになります。
