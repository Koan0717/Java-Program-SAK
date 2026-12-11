# Java Silver 対策講座 / 7-6. super

- **教科書**: Java Silver 対策講座
- **シラバス区分**: JavaSilver対策講座
- **対応回次**: 第7回
- **ページ数**: 6 ページ
- **取得日時**: 2026-12-10T07:17:38.443Z
- **URL**: https://app.bookns.jp/
- **学習リンク**: [📘 単元勉強ノート](../../notes/java-silver/07-06-super.md) ｜ [📝 確認問題](../../quiz/java-silver-quiz.md)

## 📌 単元の概要

サブクラスからスーパークラスのメソッド（`super.メソッド名()`）やコンストラクタ（`super(...)`）を呼び出す`super`キーワードを学びます。`super()`はコンストラクタの先頭に記述する必要があること、`static`メソッド内では使用できないこと、すべてのクラスが暗黙的に`java.lang.Object`を継承していることを確認します。

---

## 7-6. super

### ページ 1：第6章 継承、ポリモフィズム - super

■super
サブクラスのインスタンス内からスーパークラスで宣言されているメソッドやコンストラクタにアクセスするには、superキーワードを使用します。例えばサブクラスでスーパークラスのメソッドをオーバーライドした場合でも、このキーワードを使用するとスーパークラスのメソッドにアクセスすることができます。
superキーワードは、現在のオブジェクトから見たスーパークラスを指します。
superキーワードを使用して、メソッドを呼び出す場合は、「super. メソッド名」で行います。

[図解] サブクラス内（変数nameがない）から `super.getName();` を実行すると、赤矢印でスーパークラス内の `getName()` メソッド（`return name;`）を呼び出すことができることを示す図。

```
super.getName();
```

### ページ 2：第6章 継承、ポリモフィズム - superメソッド呼び出し使用例（Sample6_6.java）

superメソッド呼び出し使用例（Sample6_6.java 1〜21行目）

```
class StaffSp { // スーパークラス
    private String name = "名無し";
    public String getName() {
        return name;
    }
}
class ManagerSp extends StaffSp { // サブクラス
    private int salary = 5000000;
    public int getSalary() {
        return salary;
    }
    public String getName() { // オーバーライド
        return "【マネージャー】" + super.getName(); // スーパークラスで定義したメソッドの呼び出し
    }
}
class Sample6_6 {
    public static void main(String[] args) {
        StaffSp s1 = new StaffSp();
        System.out.println("-------- スーパークラス --------");
        System.out.println("名前：" + s1.getName()); // スーパークラスで定義したメソッド
        System.out.println();
```

### ページ 3：第6章 継承、ポリモフィズム - superメソッド呼び出し使用例（実行結果）

Sample6_6.java（22〜27行目）と実行結果

○ Sample6_6.javaの実行結果
-------- スーパークラス --------
名前：名無し

-------- サブクラス --------
名前：【マネージャー】名無し
給与：5000000

```
        ManagerSp m1 = new ManagerSp();
        System.out.println("-------- サブクラス --------");
        System.out.println("名前：" + m1.getName()); // サブクラスで定義したメソッド
        System.out.println("給与：" + m1.getSalary());
    }
}
```

### ページ 4：第6章 継承、ポリモフィズム - super()によるコンストラクタ呼び出し

サブクラスからスーパークラスのコンストラクタを明示的に呼び出す場合は、super() で行います。
サブクラスをインスタンス化した際、サブクラスのコンストラクタが必ず呼ばれますが、このとき、スーパークラスのコンストラクタも必ず呼ばれます。サブクラス内で、明示的にスーパークラスのどのコンストラクタを使用するのか、ということを指定していない場合は、引数のないコンストラクタが呼ばれます。なお、明示的にスーパークラスのコンストラクタを呼び出す場合は、サブクラスのコンストラクタの一番初めに記入します。それ以外の場所に記載した場合はコンパイルエラーとなります。

superコンストラクタ呼び出し使用例（Sample6_7.java 1〜14行目）

```
class StaffSsp {
    String name = "名無し";

    StaffSsp() {
        System.out.println("スーパークラス 名前：" + name);
    }
    StaffSsp(String n) {
        name = n;
        System.out.println("スーパークラス 名前：" + name);
    }
}
class ManagerSsp extends StaffSsp {
    ManagerSsp() {
        System.out.println("サブクラス 名前：" + name);
```

### ページ 5：第6章 継承、ポリモフィズム - superコンストラクタ呼び出し使用例（実行結果）

Sample6_7.java（15〜30行目）と実行結果

○ Sample6_7.javaの実行結果
-------- 引数なしのコンストラクタ --------
スーパークラス 名前：名無し
サブクラス 名前：名無し

-------- 引数ありのコンストラクタ --------
スーパークラス 名前：佐藤
サブクラス 名前：佐藤

```
    }
    ManagerSsp(String n) { // コンストラクタのオーバーロード
        super(n); // スーパークラスのコンストラクタの呼び出し。先頭に記述します。
        System.out.println("サブクラス 名前：" + name);
    }
}
public class Sample6_7 {
    public static void main(String[] args) {
        System.out.println("-------- 引数なしのコンストラクタ --------");
        ManagerSsp m1 = new ManagerSsp();

        System.out.println();
        System.out.println("-------- 引数ありのコンストラクタ --------");
        ManagerSsp m2 = new ManagerSsp("佐藤");
    }
}
```

### ページ 6：第6章 継承、ポリモフィズム - superキーワードに関しての注意点

■superキーワードに関しての注意点
superメソッドとsuper()を扱う上での注意点があります。
・サブクラスのクラスメソッド（staticメソッド）内で扱うことはできません。
サブクラスはインスタンス化されたスーパークラスにアクセスすることができます。
スーパークラスも実は、「java.lang.Object」クラスのサブクラスです。
そのため、「java.lang.Object」クラスも継承されているのでインスタンス化されていることがわかります。

[図解] 継承階層の図：`java.lang.Object` を最上位とし、その下に「スーパークラス」、さらにその下に「サブクラス1」「サブクラス2」がぶら下がる階層図。どのクラスも `java.lang.Object` を継承していることを示している。

