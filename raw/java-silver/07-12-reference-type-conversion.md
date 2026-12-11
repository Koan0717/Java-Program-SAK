# 7-12. オブジェクト参照型の型変換

## スライド 1: オブジェクト参照型の型変換（継承関係）
### オブジェクト参照型の型変換
参照型の型変換の場合では、宣言している変数の型とデータであるオブジェクト間に**継承関係**もしくは**実現関係**であることが必要です。
なお、参照型の暗黙的な型変換は、インタフェースまたはスーパークラスにないメソッドを呼び出すことができません。
また、メソッドがオーバーライドされている場合は、サブクラス側のメソッドが優先されて呼び出されます。

[図解] 「サブクラス → スーパークラス」「実装クラス → インタフェース」の上向き矢印に「暗黙的な変換」と示された関係図。

継承関係の構文：`スーパークラス名 変数名 = サブクラスのオブジェクト;`

```java
class superclass{ method(引数){} }
class subclass extends superclass{}
superclass sub = new subclass();
method(new subclass()); // void method(superclass superI){}
```

## スライド 2: オブジェクト参照型の型変換（実装関係）
実装関係の型変換の構文：`インタフェース名 変数名 = インタフェースを実装したオブジェクト;`

```java
interface インタフェース1 {}
class 実装クラス implements インタフェース1 {}
インタフェース1 w1 = new 実装クラス();
Met(new 実装クラス()); // void Met(インタフェース1 W1) {}
```

## スライド 3: 参照型の暗黙的型変換の使用例（Sample6_14.java）
```java
abstract class School {
    String name;
    public abstract void getName();
    public void setName(String n) {
        name = n;
    }
}
class Students extends School {
    public void getName() {
        System.out.println("名前 ： " + name);
    }
}

public class Sample6_14 {
    public static void main(String[] args) {
        School s1 = new Students();
        s1.setName("山田");
        s1.getName();
    }
}
```
○ `Sample6_14.java`の実行結果
```text
名前 ： 山田
```
