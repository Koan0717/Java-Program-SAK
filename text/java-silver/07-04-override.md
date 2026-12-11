# Java Silver 対策講座 / 7-4. オーバーライド

- **教科書**: Java Silver 対策講座
- **シラバス区分**: JavaSilver対策講座
- **対応回次**: 第7回
- **ページ数**: 3 ページ
- **取得日時**: 2026-12-10T07:16:44.061Z
- **URL**: https://app.bookns.jp/
- **学習リンク**: [📘 単元勉強ノート](../../notes/java-silver/07-04-override.md) ｜ [📝 確認問題](../../quiz/java-silver-quiz.md)

## 📌 単元の概要

スーパークラスで定義されたインスタンスメソッドを、サブクラスで同じシグネチャで再定義する「オーバーライド」を学びます。戻り値の型・メソッド名・引数の型と数が一致している必要があること、`final`メソッドはオーバーライドできないこと、間違い検出に`@Override`アノテーションが有効であることを確認します。

---

## 7-4. オーバーライド

### ページ 1：第6章 継承、ポリモフィズム - オーバーライド

■オーバーライド
オーバーライドとは、スーパークラスにおいて定義されているインスタンスメソッドを、サブクラス内で同じ名前で再定義することをいいます。スーパークラスのメソッドを変更することはできませんが、サブクラスに特化した機能を付与する必要がある場合などに使用します。
オーバーライドを使用する場合は、戻り値の型、インスタンスメソッド名、引数の型、引数の数がスーパークラスのメソッドと同じでなければなりません。
また、オーバーライドされる側のメソッドに finalキーワードがついてる場合、オーバーライドを行うことはできません。
オーバーライドする際に@Overrideアノテーションを付与することで、オーバーライドの間違いを検出することができます。

オーバーライド（Sample6_4.java 1〜10行目）

```
class StaffOv { // スーパークラス
    String name = "名無し";

    public void setName(String n) {
        name = n;
    }
    public String getName() {
        return name;
    }
}
```

### ページ 2：第6章 継承、ポリモフィズム - オーバーライド（Sample6_4.java 続き）

オーバーライド（Sample6_4.java 11〜30行目）

```
class ManagerOv extends StaffOv { // サブクラス
    int salary = 5000000;

    public int getSalary() {
        return salary;
    }

    @Override // アノテーション
    public String getName() { // オーバーライド
        return "【マネージャー】" + name;
    }
}
class Sample6_4 {
    public static void main(String[] args) {
        StaffOv s1 = new StaffOv();
        System.out.println("-------- スーパークラス --------");
        System.out.println("名前：" + s1.getName()); // スーパークラスで定義したメソッド

        System.out.println();
        ManagerOv m1 = new ManagerOv();
```

### ページ 3：第6章 継承、ポリモフィズム - オーバーライド（実行結果）

Sample6_4.java（31〜36行目）と実行結果

○ Sample6_4.javaの実行結果
-------- スーパークラス --------
名前：名無し

-------- サブクラス --------
名前：【マネージャー】田中
給与：5000000

```
        System.out.println("-------- サブクラス --------");
        m1.setName("田中");
        System.out.println("名前：" + m1.getName()); // サブクラスで定義したメソッド
        System.out.println("給与：" + m1.getSalary());
    }
}
```

