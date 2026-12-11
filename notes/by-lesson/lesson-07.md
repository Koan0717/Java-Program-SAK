# 📗 第7回：[Java Silver] 継承、ポリモフィズム1 まとめノート

> [📚 総合目次](../../README.md) ｜ [📝 第7回 確認問題](../../quiz/by-lesson/lesson-07-quiz.md)

## ✅ この回の学習成果チェックリスト

- [ ] 継承およびオーバーライドの方法を理解できること。
- [ ] 抽象クラスを説明できること。

## 📘 Java Silver 対策講座 / 7-1. ポイント

> [📄 完全テキスト](../../text/java-silver/07-01-point.md) ｜ [📘 単元別ノート](../java-silver/07-01-point.md)

### 📌 単元要約

第6章「継承、ポリモフィズム」の学習ポイントをまとめた導入単元です。クラスの継承を軸に、オーバーロード、オーバーライド、抽象クラス、インタフェース、型変換・キャストといったオブジェクト指向の中核テーマを概観します。

### 📝 要点サマリー

- 第6章の中心テーマは「クラスの継承」と「ポリモフィズム」である。
- 主要トピックとして、継承・オーバーロード・オーバーライド・抽象クラス・インタフェース・型変換/キャストを学ぶ。

### 💻 重要コマンド・コード例

（コード例なし）

### 📖 重要用語の解説

| 用語 | 意味・解説 |
|---|---|
| 継承 | 既存クラスのメンバを引き継いで新しいクラスを拡張するオブジェクト指向の仕組み。 |
| ポリモフィズム | 多態性。継承・オーバーライド・インタフェース・型変換などを通じて同じ操作で異なる振る舞いを実現する概念。 |

### ✍️ 自分のメモ

> ここに分からなかった点・覚えたいことを書く

## 📘 Java Silver 対策講座 / 7-2. クラスの継承

> [📄 完全テキスト](../../text/java-silver/07-02-class-inheritance.md) ｜ [📘 単元別ノート](../java-silver/07-02-class-inheritance.md)

### 📌 単元要約

既存のクラス（スーパークラス）のメンバを新しいクラス（サブクラス）が引き継ぐ「継承」の仕組みと、`extends`キーワードによる構文を学びます。Javaでは多重継承が禁止されていること、`final`クラスは継承できないこと、さらにサブクラスのインスタンス化時にスーパークラスの引数なしコンストラクタが自動的に先に呼ばれる動作を確認します。

### 📝 要点サマリー

- 継承は `class サブクラス名 extends スーパークラス名 {}` で宣言する。
- Javaでは複数クラスを同時に継承する「多重継承」はできないが、多段継承（継承したクラスをさらに継承）は可能。
- `final`キーワードが付いたクラスは継承（サブクラス作成）ができない。
- サブクラスをインスタンス化すると、まずスーパークラスの引数なしコンストラクタが自動的に呼び出される。

### 💻 重要コマンド・コード例

**ページ1（第6章 継承、ポリモフィズム - クラスの継承）**

```
class 犬 extends 動物 { }
```

**ページ2（第6章 継承、ポリモフィズム - クラスの継承）**

```
class Staff{
  String name;
  void getName(){...}
}

class Manager extends Staff{
  int salary;
  void getSalary(){...}
}
```

**ページ3（第6章 継承、ポリモフィズム - クラスの継承（Sample6_1.java））**

```
class Animal { // スーパークラス
    private String voice;
    private String name;

    public Animal() { // コンストラクタ
        System.out.println("動物を登録しました。");
    }
    public void setAnimal(String n, String v) {
        name = n;
        voice = v;
    }
    public void showAnimal() {
        System.out.println("名前は" + name + "で" + voice + "と鳴きます。");
    }
}
class Dogs extends Animal { // サブクラス
    Dogs() {
        System.out.println("犬が登録されました。");
    }
}
```

**ページ4（第6章 継承、ポリモフィズム - クラスの継承（実行結果））**

```
public class Sample6_1 {
    public static void main(String[] args) {
        Dogs d1 = new Dogs(); // サブクラスをインスタンス化
        d1.setAnimal("クッキー", "わんわん");
        d1.showAnimal();
    }
}
```

### 📖 重要用語の解説

| 用語 | 意味・解説 |
|---|---|
| スーパークラス（親クラス） | 継承元となる既存のクラス。共通の属性や操作を定義する。 |
| サブクラス（子クラス） | スーパークラスを継承し、独自の属性や操作を追加・拡張するクラス。 |
| extends | クラスの継承を宣言するためのJavaキーワード。 |
| 多重継承 | 1つのクラスが複数のクラスを同時に継承すること。Javaではクラスの多重継承は禁止されている。 |

### ✍️ 自分のメモ

> ここに分からなかった点・覚えたいことを書く

## 📘 Java Silver 対策講座 / 7-3. オーバーロード

> [📄 完全テキスト](../../text/java-silver/07-03-overload.md) ｜ [📘 単元別ノート](../java-silver/07-03-overload.md)

### 📌 単元要約

1つのクラス内で引数の型や数が異なる同名メソッドを複数定義する「オーバーロード」の仕組みを学びます。呼び出し時の引数に応じて適切なメソッドが自動選択されること、戻り値の型だけが異なる定義はコンパイルエラーになること、さらにコンストラクタでも同様にオーバーロードできることを確認します。

### 📝 要点サマリー

- オーバーロードは、1つのクラス内で「引数の型または数（並び順）」が異なる同名メソッドを複数定義する仕組み。
- メソッド名と引数の型・数が同じで、戻り値の型だけが異なる場合はコンパイルエラーとなる。
- コンストラクタもメソッドと同様に、引数の数や型を変えてオーバーロードできる。

### 💻 重要コマンド・コード例

**ページ1（第6章 継承、ポリモフィズム - オーバーロード）**

```
class Human {
    private String name = "名無し";
    private int age = 0;

    public void setData() { // 引数なし
    }
    public void setData(String n) { // 引数1つ
        name = n;
    }
    public void setData(String n, int a) { // 引数2つ
        name = n;
        age = a;
    }
    public void showData() {
        System.out.println("名前は" + name + "さんです。年齢は" + age + "歳です。");
```

**ページ2（第6章 継承、ポリモフィズム - オーバーロード（実行結果））**

```
}
}

public class Sample6_2 {
    public static void main(String[] args) {
        Human h1 = new Human(); // 引数なし
        h1.setData();
        h1.showData();
        h1.setData("高橋");
        h1.showData();
        h1.setData("鈴木", 25);
        h1.showData();
    }
}
```

**ページ3（第6章 継承、ポリモフィズム - コンストラクタのオーバーロード）**

```
class Car3 {
    private String color = "決まっていません";
    private int number = 0;

    public Car3() {
    }
    public Car3(String c) {
        color = c;
    }
    public Car3(String c, int n) {
        color = c;
        number = n;
    }
    public void show() {
        System.out.println("色は[" + color + "]でナンバーは[" + number + "]です。");
    }
}
```

**ページ4（第6章 継承、ポリモフィズム - コンストラクタのオーバーロード（実行結果））**

```
public class Sample6_3 {
    public static void main(String[] args) {
        Car3 car1 = new Car3();
        Car3 car2 = new Car3("red");
        Car3 car3 = new Car3("green", 1234);

        car1.show();
        car2.show();
        car3.show();
    }
}
```

### 📖 重要用語の解説

| 用語 | 意味・解説 |
|---|---|
| オーバーロード | 1つのクラス内で引数の型や数が異なる同一名のメソッドを複数定義すること。 |
| コンストラクタのオーバーロード | 引数の数やデータ型が異なる複数のコンストラクタを定義し、インスタンス生成時の初期化方法を選べるようにすること。 |

### ✍️ 自分のメモ

> ここに分からなかった点・覚えたいことを書く

## 📘 Java Silver 対策講座 / 7-4. オーバーライド

> [📄 完全テキスト](../../text/java-silver/07-04-override.md) ｜ [📘 単元別ノート](../java-silver/07-04-override.md)

### 📌 単元要約

スーパークラスで定義されたインスタンスメソッドを、サブクラスで同じシグネチャで再定義する「オーバーライド」を学びます。戻り値の型・メソッド名・引数の型と数が一致している必要があること、`final`メソッドはオーバーライドできないこと、間違い検出に`@Override`アノテーションが有効であることを確認します。

### 📝 要点サマリー

- オーバーライドは、スーパークラスのインスタンスメソッドをサブクラスで再定義して振る舞いを特化させる仕組み。
- 戻り値の型・メソッド名・引数の型・引数の数がスーパークラスのメソッドと一致している必要がある。
- `final`キーワードが付いたメソッドはオーバーライドできない。
- `@Override`アノテーションを付けると、シグネチャの記述ミスなどをコンパイル時に検出できる。

### 💻 重要コマンド・コード例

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

### 📖 重要用語の解説

| 用語 | 意味・解説 |
|---|---|
| オーバーライド | スーパークラスのインスタンスメソッドを、サブクラス内で同じ名前・引数・戻り値の型で再定義すること。 |
| @Overrideアノテーション | メソッドがオーバーライドであることを明示し、記述ミス（タイプミスや引数不一致など）をコンパイル時に検出させるアノテーション。 |

### ✍️ 自分のメモ

> ここに分からなかった点・覚えたいことを書く

## 📘 Java Silver 対策講座 / 7-5. final修飾子

> [📄 完全テキスト](../../text/java-silver/07-05-final-modifier.md) ｜ [📘 単元別ノート](../java-silver/07-05-final-modifier.md)

### 📌 単元要約

`final`修飾子をクラス・変数・メソッドにそれぞれ適用したときの意味の違いを学びます。クラスでは継承禁止、変数では定数化（再代入不可）、メソッドではオーバーライド禁止となり、インスタンス変数とローカル変数の初期化ルールの違いもサンプルコードで確認します。

### 📝 要点サマリー

- クラスに `final` を付けると継承禁止（サブクラス作成不可）になる。
- 変数に `final` を付けると定数となり、後から値を変更できない。
- メソッドに `final` を付けるとオーバーライド禁止になる。
- インスタンス変数はデフォルト値（intなら0）で初期化されるが、ローカル変数は未初期化のまま参照するとコンパイルエラーになる。

### 💻 重要コマンド・コード例

**ページ1（第6章 継承、ポリモフィズム - final修飾子）**

```
[アクセス修飾子] final class クラス名{ }
```

**ページ1（第6章 継承、ポリモフィズム - final修飾子）**

```
[アクセス修飾子] final 戻り値の型 メソッド名(引数){ }
```

**ページ2（第6章 継承、ポリモフィズム - final変数の例（Sample6_5.java））**

```
class FinTest {
    final int a = 15; // final指定のインスタンス変数です
    static final int b = 25; // final指定のstatic変数です
    static int c = 35; // static変数です（変更可能）
    int d = 45; // インスタンス変数です
    int e; // インスタンス変数です（デフォルト値で初期化）

    void method() {
        int f; // ローカル変数（初期化されてません）
        System.out.println("a  " + a);
        System.out.println("b  " + b);
        System.out.println("c  " + c);
        System.out.println("d  " + d);
        System.out.println("e  " + e);
        // System.out.println("f   " +f); //初期化されてないのでコンパイルエラー
    }
}
```

**ページ3（第6章 継承、ポリモフィズム - final変数の例（実行結果））**

```
public class Sample6_5 {
    public static void main(String[] args) {
        // FinTest.b=50;//b はfinalなので変更不可です
        FinTest.c = 50; // c は変更可能

        FinTest f = new FinTest();
        f.method();
    }
}
```

### 📖 重要用語の解説

| 用語 | 意味・解説 |
|---|---|
| finalクラス | `final`修飾子が付いたクラス。他のクラスから継承することができない。 |
| final変数 | `final`修飾子が付いた変数。定数となり、一度代入した値を変更できない。 |
| finalメソッド | `final`修飾子が付いたメソッド。サブクラスでオーバーライドすることができない。 |

### ✍️ 自分のメモ

> ここに分からなかった点・覚えたいことを書く

## 📘 Java Silver 対策講座 / 7-6. super

> [📄 完全テキスト](../../text/java-silver/07-06-super.md) ｜ [📘 単元別ノート](../java-silver/07-06-super.md)

### 📌 単元要約

サブクラスからスーパークラスのメソッド（`super.メソッド名()`）やコンストラクタ（`super(...)`）を呼び出す`super`キーワードを学びます。`super()`はコンストラクタの先頭に記述する必要があること、`static`メソッド内では使用できないこと、すべてのクラスが暗黙的に`java.lang.Object`を継承していることを確認します。

### 📝 要点サマリー

- `super.メソッド名()` で、オーバーライド後のサブクラス内からスーパークラスのメソッドを呼び出せる。
- `super(...)` でスーパークラスのコンストラクタを明示的に呼び出せるが、必ずサブクラスのコンストラクタの先頭に記述する（先頭以外はコンパイルエラー）。
- 明示的に `super(...)` を書かない場合、スーパークラスの引数なしコンストラクタが自動的に呼ばれる。
- `super` はクラスメソッド（`static`メソッド）内では使用できない。
- すべてのクラスは最上位クラスである `java.lang.Object` のサブクラスである。

### 💻 重要コマンド・コード例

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

### 📖 重要用語の解説

| 用語 | 意味・解説 |
|---|---|
| super | 現在のオブジェクトから見たスーパークラスを指すキーワード。メソッド呼び出し（`super.メソッド名()`）に使う。 |
| super() | サブクラスのコンストラクタ先頭からスーパークラスのコンストラクタを明示的に呼び出す構文。 |
| java.lang.Object | Javaのすべてのクラスの最上位に位置するスーパークラス。 |

### ✍️ 自分のメモ

> ここに分からなかった点・覚えたいことを書く

## 📘 Java Silver 対策講座 / 7-7. this

> [📄 完全テキスト](../../text/java-silver/07-07-this.md) ｜ [📘 単元別ノート](../java-silver/07-07-this.md)

### 📌 単元要約

現在実行中のオブジェクト自身を指す参照変数`this`キーワードの使い方を学びます。`this.変数名`による引数とインスタンス変数の区別、`this.メソッド名()`による自クラスメソッド呼び出し、`this()`による同一クラス内の別コンストラクタ呼び出し（先頭記述必須）を確認します。

### 📝 要点サマリー

- `this` は現在実行中のオブジェクト自身を表す参照変数である。
- `this.変数名` で、引数名と同名のインスタンス変数を明確に区別して参照できる。
- `this.メソッド名()` で自オブジェクトの別メソッドを呼び出せる。
- `this(...)` で同一クラス内の別コンストラクタを呼び出せるが、`super()` と同様にコンストラクタの先頭に記述する必要がある。

### 💻 重要コマンド・コード例

**ページ1（第6章 継承、ポリモフィズム - this）**

```
class StaffTs {
    StaffTs() {
        this("佐藤"); // このthisはコンストラクタを指す。先頭に記述する。
    }
    StaffTs(String name) { // this("佐藤")はここを呼び出している
        System.out.println("名前：" + name);
    }
    public void methodM1() {
        System.out.println("メソッドM1");
    }
    public void methodM2() {
        this.methodM1();
        System.out.println("メソッドM2");
    }
```

**ページ2（第6章 継承、ポリモフィズム - thisメソッドとコンストラクタの呼び出し（実行結果））**

```
}
class Sample6_8 {
    public static void main(String[] args) {
        System.out.println("---- コンストラクタ呼び出し ----");
        StaffTs s1 = new StaffTs();
        System.out.println("---- メソッド呼び出し ----");
        s1.methodM1();
        s1.methodM2();
    }
}
```

**ページ3（第6章 継承、ポリモフィズム - thisによるインスタンス変数の参照）**

```
class StaffTh {
    private String name = "名無し";
    public void setName(String name) {
        System.out.println("name = " + name); // 引数のname
        System.out.println("this.name = " + this.name); // インスタンス変数のname
        this.name = name;
        System.out.println("this.name = " + this.name);
    }
}
class Sample6_9 {
    public static void main(String[] args) {
        StaffTh s1 = new StaffTh();
        System.out.println("---- メソッド呼び出し ----");
        s1.setName("田中");
    }
}
```

### 📖 重要用語の解説

| 用語 | 意味・解説 |
|---|---|
| this | 現在実行中のオブジェクト自身を表す参照変数。`this.変数名` や `this.メソッド名()` で自クラスのメンバを明示する。 |
| this() | 同一クラス内の別のコンストラクタを呼び出す構文。コンストラクタの先頭に記述する必要がある。 |

### ✍️ 自分のメモ

> ここに分からなかった点・覚えたいことを書く

## 📘 Java Silver 対策講座 / 7-8. 抽象クラス

> [📄 完全テキスト](../../text/java-silver/07-08-abstract-class.md) ｜ [📘 単元別ノート](../java-silver/07-08-abstract-class.md)

### 📌 単元要約

処理内容を持たない「抽象メソッド」を含むことができる「抽象クラス（`abstract class`）」の構文と役割を学びます。抽象クラス自体は直接インスタンス化できず、継承したサブクラスですべての抽象メソッドをオーバーライドして実装する必要があること、また共通処理やコンストラクタは抽象クラス側に持たせられることを確認します。

### 📝 要点サマリー

- 抽象クラスは `abstract class クラス名`、抽象メソッドは `abstract 戻り値型 メソッド名();`（`{}` は書かず `;` で終了）と記述する。
- `class abstract クラス名` の語順や、抽象メソッドに `{}` を書くことはコンパイルエラーになる。
- 抽象クラス自身は `new` で直接インスタンス化できないが、コンストラクタを持つことはできる。
- 抽象クラスを `extends` で継承した具象サブクラスは、すべての抽象メソッドをオーバーライドして実装する必要がある。
- 共通部分を抽象クラスにまとめ、サブクラスごとに異なる処理だけを独自実装させる設計に役立つ。

### 💻 重要コマンド・コード例

**ページ1（第6章 継承、ポリモフィズム - 抽象クラス）**

```
abstract class クラス名 {
    abstract 戻り値の型 メソッド名(引数の型1 引数名1, ...);
    戻り値の型 メソッド名(引数の型1 引数名1, ...) {}
}
```

**ページ2（第6章 継承、ポリモフィズム - 抽象クラスの継承と実装）**

```
abstract class A { // abstractクラス宣言
    String str = "aaa";
    public abstract void show(); // abstractメソッド
}
class B extends A { // サブクラス
    public void show() { // オーバーライド
        System.out.println(str);
    }
}
```

**ページ4（第6章 継承、ポリモフィズム - 抽象クラスの使用例（Sample6_10.java））**

```
abstract class Car { // 抽象クラス
    Car() { // コンストラクタは使用できます。
        System.out.println("自動車を作成します");
    }
    abstract public String setLight(); // 抽象メソッド
}
class CarA extends Car { // 抽象クラスを継承したサブクラス(A社)
    CarA() {
        System.out.println("A社のパーツを使います。");
    }
    public String setLight() { // オーバーライド
        return "丸ライト";
    }
}
class CarB extends Car { // 抽象クラスを継承したサブクラス(B社)
    CarB() {
        System.out.println("B社のパーツを使います。");
    }
    public String setLight() { // オーバーライド
        return "四角ライト";
    }
}
```

**ページ5（第6章 継承、ポリモフィズム - 抽象クラスの使用例（実行結果））**

```
class Sample6_10 {
    public static void main(String[] args) {
        Car a1 = new CarA(); // インスタンス化できるのはサブクラス
        System.out.println("ライトは" + a1.setLight() + "を取り付けました");

        System.out.println(); // 改行

        Car b1 = new CarB();
        System.out.println("ライトは" + b1.setLight() + "を取り付けました");
    }
}
```

### 📖 重要用語の解説

| 用語 | 意味・解説 |
|---|---|
| 抽象クラス（abstractクラス） | `abstract`キーワードを付けて宣言する、直接インスタンス化できないクラス。共通機能と抽象メソッドを定義する。 |
| 抽象メソッド（abstractメソッド） | 処理内容（`{}`）を持たずセミコロンで終わるメソッド。サブクラスでのオーバーライドを強制する。 |
| 具象クラス | 抽象クラスとは対照的に、すべての処理が実装されており直接インスタンス化できる通常のクラス。 |

### ✍️ 自分のメモ

> ここに分からなかった点・覚えたいことを書く
