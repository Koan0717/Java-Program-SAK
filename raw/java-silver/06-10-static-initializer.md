# 6-10. staticイニシャライザ

## 要約
クラスが初めて参照されたときに一度だけ実行される「staticイニシャライザ（静的初期化）」の構文と実行タイミングを学ぶ単元です。複数回インスタンス化しても `static { ... }` ブロックは最初の1回しか実行されないことを `TestClass` のサンプルで確認します。

---

## スライド 1: 第5章 クラス定義 staticイニシャライザ
■ staticイニシャライザ
static修飾子は変数、メソッドだけでなくstaticイニシャライザを定義することもできます。staticイニシャライザとは、クラスが初めて参照された時に一度だけ呼び出される処理のことです。静的初期化とも呼ばれています。各クラスを初期化する前、またはmain()メソッドが呼び出される前に行いたい処理がある場合に使用します。構文は以下の通りです。
```java
static データ型 変数;
static {
    処理;
}
```
staticイニシャライザの使用例(Sample5_9.java)
```java
class TestClass {
    static int count = 0;
    static {
        count++;
        System.out.println("count : " + count);
    }
    int num;
    public TestClass(int i) {
        num = i;
    }
```

---

## スライド 2: 第5章 クラス定義 staticイニシャライザ
Sample5_9.java（続き）
```java
    void getNumber() {
        System.out.println(num);
    }
}

public class Sample5_9 {
    public static void main(String[] args) {
        TestClass[] tc1 = { new TestClass(10),
                            new TestClass(20),
                            new TestClass(30),
                            new TestClass(40), };
        for (TestClass tc2 : tc1) {
            tc2.getNumber();
        }
    }
}
```
○ Sample5_9.javaの実行結果
```text
count : 1
10
20
30
40
```
