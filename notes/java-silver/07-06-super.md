# 📘 Java Silver 対策講座 / 7-6. super 勉強ノート

> [📄 完全テキスト](../../text/java-silver/07-06-super.md) ｜ [📝 確認問題](../../quiz/java-silver-quiz.md) ｜ [第7回まとめ](../by-lesson/lesson-07.md)

## ✅ 学習成果チェックリスト（シラバス）

- [ ] 継承およびオーバーライドの方法を理解できること。
- [ ] 抽象クラスを説明できること。

## 📌 単元要約

サブクラスからスーパークラスのメソッド（`super.メソッド名()`）やコンストラクタ（`super(...)`）を呼び出す`super`キーワードを学びます。`super()`はコンストラクタの先頭に記述する必要があること、`static`メソッド内では使用できないこと、すべてのクラスが暗黙的に`java.lang.Object`を継承していることを確認します。

## 📝 要点サマリー

- `super.メソッド名()` で、オーバーライド後のサブクラス内からスーパークラスのメソッドを呼び出せる。
- `super(...)` でスーパークラスのコンストラクタを明示的に呼び出せるが、必ずサブクラスのコンストラクタの先頭に記述する（先頭以外はコンパイルエラー）。
- 明示的に `super(...)` を書かない場合、スーパークラスの引数なしコンストラクタが自動的に呼ばれる。
- `super` はクラスメソッド（`static`メソッド）内では使用できない。
- すべてのクラスは最上位クラスである `java.lang.Object` のサブクラスである。

## 💻 重要コマンド・コード例

**ページ1（第6章 継承、ポリモフィズム - super）**

```
super.getName();
```

**ページ2（第6章 継承、ポリモフィズム - superメソッド呼び出し使用例（Sample6_6.java））**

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

**ページ3（第6章 継承、ポリモフィズム - superメソッド呼び出し使用例（実行結果））**

```
ManagerSp m1 = new ManagerSp();
        System.out.println("-------- サブクラス --------");
        System.out.println("名前：" + m1.getName()); // サブクラスで定義したメソッド
        System.out.println("給与：" + m1.getSalary());
    }
}
```

**ページ4（第6章 継承、ポリモフィズム - super()によるコンストラクタ呼び出し）**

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

**ページ5（第6章 継承、ポリモフィズム - superコンストラクタ呼び出し使用例（実行結果））**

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

## 📖 重要用語の解説

| 用語 | 意味・解説 |
|---|---|
| super | 現在のオブジェクトから見たスーパークラスを指すキーワード。メソッド呼び出し（`super.メソッド名()`）に使う。 |
| super() | サブクラスのコンストラクタ先頭からスーパークラスのコンストラクタを明示的に呼び出す構文。 |
| java.lang.Object | Javaのすべてのクラスの最上位に位置するスーパークラス。 |

## ✍️ 自分のメモ

> ここに分からなかった点・覚えたいことを書く
