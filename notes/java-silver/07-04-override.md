# 📘 Java Silver 対策講座 / 7-4. オーバーライド 勉強ノート

> [📄 完全テキスト](../../text/java-silver/07-04-override.md) ｜ [📝 確認問題](../../quiz/java-silver-quiz.md) ｜ [第7回まとめ](../by-lesson/lesson-07.md)

## ✅ 学習成果チェックリスト（シラバス）

- [ ] 継承およびオーバーライドの方法を理解できること。
- [ ] 抽象クラスを説明できること。

## 📌 単元要約

スーパークラスで定義されたインスタンスメソッドを、サブクラスで同じシグネチャで再定義する「オーバーライド」を学びます。戻り値の型・メソッド名・引数の型と数が一致している必要があること、`final`メソッドはオーバーライドできないこと、間違い検出に`@Override`アノテーションが有効であることを確認します。

## 📝 要点サマリー

- オーバーライドは、スーパークラスのインスタンスメソッドをサブクラスで再定義して振る舞いを特化させる仕組み。
- 戻り値の型・メソッド名・引数の型・引数の数がスーパークラスのメソッドと一致している必要がある。
- `final`キーワードが付いたメソッドはオーバーライドできない。
- `@Override`アノテーションを付けると、シグネチャの記述ミスなどをコンパイル時に検出できる。

## 💻 重要コマンド・コード例

**ページ1（第6章 継承、ポリモフィズム - オーバーライド）**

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

**ページ2（第6章 継承、ポリモフィズム - オーバーライド（Sample6_4.java 続き））**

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

**ページ3（第6章 継承、ポリモフィズム - オーバーライド（実行結果））**

```
System.out.println("-------- サブクラス --------");
        m1.setName("田中");
        System.out.println("名前：" + m1.getName()); // サブクラスで定義したメソッド
        System.out.println("給与：" + m1.getSalary());
    }
}
```

## 📖 重要用語の解説

| 用語 | 意味・解説 |
|---|---|
| オーバーライド | スーパークラスのインスタンスメソッドを、サブクラス内で同じ名前・引数・戻り値の型で再定義すること。 |
| @Overrideアノテーション | メソッドがオーバーライドであることを明示し、記述ミス（タイプミスや引数不一致など）をコンパイル時に検出させるアノテーション。 |

## ✍️ 自分のメモ

> ここに分からなかった点・覚えたいことを書く
