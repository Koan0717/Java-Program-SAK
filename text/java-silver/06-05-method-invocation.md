# Java Silver 対策講座 / 6-5. メソッドの呼び出し

- **教科書**: Java Silver 対策講座
- **シラバス区分**: JavaSilver対策講座
- **対応回次**: 第4回
- **ページ数**: 5 ページ
- **取得日時**: 2026-12-10T07:10:22.282Z
- **URL**: https://app.bookns.jp/
- **学習リンク**: [📘 単元勉強ノート](../../notes/java-silver/06-05-method-invocation.md) ｜ [📝 確認問題](../../quiz/java-silver-quiz.md)

## 📌 単元の概要

インスタンスメソッドとstaticメソッドの呼び出し方と制約を学ぶ単元です。インスタンスメソッドは `参照変数名.メソッド名()` で呼び出し、staticメソッドは `クラス名.メソッド名()` に加えて `参照変数名.staticメソッド名()` でも呼び出せることを確認します。また、staticメソッドから同クラス内の非staticメソッドを直接呼び出すとコンパイルエラーになる重要ルールを習得します。

---

## 6-5. メソッドの呼び出し

### ページ 1：第5章 クラス定義 メソッドの呼び出し

○ メソッドの呼び出し
インスタンス化されたオブジェクトのメソッドを呼び出すには、参照変数名.メソッド名() で行います。

メソッド呼び出し(Sample5_3.java)
[図解] `Teacher` クラス内で `String name;`（フィールド又はインスタンス変数、変数名は name）、`setName(String x)`（メソッド又は関数、メソッド名は setName）、`getName()`（メソッド又は関数、メソッド名は getName）が定義されている。

```
class Teacher {
    String name;

    void setName(String x) {
        name = x;
    }

    String getName() {
        return name;
    }
}

class Sample5_3 {
    public static void main(String[] args) {
```

### ページ 2：第5章 クラス定義 メソッドの呼び出し

Sample5_3.java（続き）

○ Sample5_3.javaの実行結果
名前：佐藤さん
名前：田中さん

```
        // 佐藤さんオブジェクトをインスタンス化しメソッドを呼び出し名前を代入
        Teacher s1 = new Teacher();
        s1.setName("佐藤さん");

        // 田中さんオブジェクトをインスタンス化しメソッドを呼び出し名前を代入
        Teacher s2 = new Teacher();
        s2.setName("田中さん");

        // 名前を表示
        System.out.println("名前：" + s1.getName());
        System.out.println("名前：" + s2.getName());
    }
}
```

### ページ 3：第5章 クラス定義 メソッドの呼び出し

○ メソッド名
メソッド名は、識別子の規則に従えば、任意の名前を付けることができます。

○ 引数型と引数名
引数はメソッドの呼び出し元から渡された値をメソッド内で実行させるために記入します。
引数型は渡される値の型、引数名は渡される値をメソッド内で使用する際の変数名を表します。
引数を0個以上指定することができますが、「引数型 引数名」の後にカンマで区切って増やします。
渡される値がない場合は単に( )を記載します。

○ staticメソッド（クラスメソッド）
staticメソッドは、定義する構文の先頭にstaticキーワードを記入して使用します。
注意としてstaticメソッドから自身のクラス内のstaticでないメソッドは実行することはできません。

```
class Human {
    static void show(){ //staticメソッド
        System.out.println("staticメソッド");
        show2(); //staticでないメソッドを呼んでいますが、これはコンパイルエラーになります。
    }
    void show2(){
        System.out.println("非staticメソッド");
    }
}
```

### ページ 4：第5章 クラス定義 メソッドの呼び出し

■メソッドの呼び出し
インスタンスメソッドの呼び出しは、「参照変数名.メソッド名」で行います。
staticメソッドは、「クラス名.メソッド名」で行います。
ただし、staticメソッドはインスタンスメソッドと同様に「参照変数名.staticメソッド名」でも行うことができます。

メソッドの呼び出し例(Sample5_4.java)

```
class MetTest {
    static void metTest1() { // staticメソッドの定義です
        System.out.println("staticメソッドが呼ばれました。");
    }
    void metTest2() { // インスタンスメソッドの定義です
        System.out.println("インスタンスメソッドが呼ばれました。");
    }
}

public class Sample5_4 {
    public static void main(String[] args) {
        MetTest.metTest1(); // クラス名.Staticメソッド名
        // MetTest.metTest2(); //staticメソッドでないので不可
        System.out.println();
```

### ページ 5：第5章 クラス定義 メソッドの呼び出し

Sample5_4.java（続き）

○ Sample5_4.javaの実行結果
staticメソッドが呼ばれました。

staticメソッドが呼ばれました。
インスタンスメソッドが呼ばれました。

```
        MetTest mt = new MetTest(); // インスタンス化
        mt.metTest1(); // staticメソッドはこの呼び出しでも可
        mt.metTest2(); // 参照変数名.メソッド名
    }
}
```

