# 📗 第6回：[Java Silver] クラス2 まとめノート

> [📚 総合目次](../../README.md) ｜ [📝 第6回 確認問題](../../quiz/by-lesson/lesson-06-quiz.md)

## ✅ この回の学習成果チェックリスト

- [ ] コンストラクタ、インスタンス化の説明ができること。
- [ ] パッケージとアクセス修飾子の関係を説明できること。
- [ ] ガベージコレクションについて説明できること。
- [ ] 必要なクラスをimportできること。

## 📘 Java Silver 対策講座 / 6-6. インスタンス化

> [📄 完全テキスト](../../text/java-silver/06-06-instantiation.md) ｜ [📘 単元別ノート](../java-silver/06-06-instantiation.md)

### 📌 単元要約

`new` キーワードを用いてクラスからオブジェクトを生成する「インスタンス化」の仕組みと、生成したオブジェクトに対するメソッド呼び出しを学ぶ単元です。1つの `Car` クラス（設計図）から3つの異なるオブジェクト（`car1`〜`car3`）を作成し、それぞれに色・ナンバー・燃料を設定して表示する流れをサンプルコードで確認します。

### 📝 要点サマリー

- インスタンス化は `クラス名 変数名 = new クラス名();` の構文で行う
- 1つのクラス（設計図）から複数の独立したオブジェクトを生成できる
- `new クラス名()` でオブジェクトを生成し、`=` で参照変数に代入することで操作可能になる
- 生成した各オブジェクトに対して `参照変数名.メソッド名(引数);` で個別に状態を設定・取得できる

### 💻 重要コマンド・コード例

**ページ1（第5章 クラス定義 インスタンス化）**

```
クラス名 変数名 = new クラス名();
```

**ページ2（第5章 クラス定義 インスタンス化）**

```
参照変数名.メソッド名(引数);
```

**ページ2（第5章 クラス定義 インスタンス化）**

```
car1.setColor("red");
```

**ページ3（第5章 クラス定義 インスタンス化）**

```
参照変数名.メソッド名();
```

**ページ4（第5章 クラス定義 インスタンス化）**

```
public class Sample5_5 {
    public static void main(String[] args) {
        // インスタンス化
        Car car1 = new Car();
        Car car2 = new Car();
        Car car3 = new Car();

        // メソッドの呼び出し
        car1.setColor("red"); // 車の色
        car2.setColor("blue");
        car3.setColor("green");

        car1.setNumber(100); // 車のナンバー
        car2.setNumber(200);
        car3.setNumber(300);

        car1.setGas(20.5); // 車の燃料
        car2.setGas(30.5);
        car3.setGas(40.5);

        car1.show(); // すべて表示
```

**ページ5（第5章 クラス定義 インスタンス化）**

```
car2.show();
        car3.show();
    }
}

class Car {
    String color;
    int number;
    double gas;

    public void setColor(String c) {
        color = c;
    }

    public void setNumber(int n) {
        number = n;
    }

    public void setGas(double g) {
        gas = g;
    }
```

**ページ6（第5章 クラス定義 インスタンス化）**

```
public void show() {
        System.out.println("車の色は " + color + " ナンバーは [" + number + "] 燃料は [" + gas + "] ");
    }
}
```

### 📖 重要用語の解説

| 用語 | 意味・解説 |
|---|---|
| newキーワード | クラスをインスタンス化して新しいオブジェクトを生成するための演算子。 |
| 参照変数 | インスタンス化されたオブジェクトの参照（場所）を保持する変数。 |

### ✍️ 自分のメモ

> ここに分からなかった点・覚えたいことを書く

## 📘 Java Silver 対策講座 / 6-7. 変数のスコープ

> [📄 完全テキスト](../../text/java-silver/06-07-variable-scope.md) ｜ [📘 単元別ノート](../java-silver/06-07-variable-scope.md)

### 📌 単元要約

Javaにおける変数の有効範囲「スコープ」のルールを学ぶ単元です。クラスブロック直下のインスタンス変数はクラス全体から参照でき、メソッド内やfor文内で宣言されたローカル変数はそのブロック内でのみ有効であることを確認します。

### 📝 要点サマリー

- 変数は使用する場所より前であれば宣言できるが、宣言したブロックの範囲（スコープ）外からはアクセスできない
- 変数の宣言位置によって呼び名・寿命・保存されるメモリ領域が変わる
- メソッド内で宣言したローカル変数は他のメソッドから参照できない
- for文で宣言したカウンタ変数（`for (int i = 0; ...)`）はforブロック内のみ有効

### 💻 重要コマンド・コード例

**ページ1（第5章 クラス定義 変数のスコープ）**

```
public class Sample5_6 {
    int x = 2;
    void add() {
        int y = 5;
        System.out.println(x + y);
    }
    void scopeSample() {
        for (int i = 0; i < x; i++) {
            System.out.println(i);
            // System.out.println(y); // 変数 y は、ここで利用できない
        }
    }
}
```

### 📖 重要用語の解説

| 用語 | 意味・解説 |
|---|---|
| スコープ | 宣言した変数を使用（アクセス）できる有効範囲のこと。ブロック `{ }` 単位で決まる。 |

### ✍️ 自分のメモ

> ここに分からなかった点・覚えたいことを書く

## 📘 Java Silver 対策講座 / 6-8. コンストラクタ

> [📄 完全テキスト](../../text/java-silver/06-08-constructors.md) ｜ [📘 単元別ノート](../java-silver/06-08-constructors.md)

### 📌 単元要約

クラスのインスタンス化と同時に自動呼び出しされ、オブジェクトの初期化を行う「コンストラクタ」の定義と使い方を学ぶ単元です。クラス名と同名・戻り値の型なし（voidも不要）・オーバーロード可能というルールと、引数付きコンストラクタでインスタンス生成と初期化を簡潔に書く例（`Trainer`, `Car2`）を確認します。

### 📝 要点サマリー

- コンストラクタはクラスをインスタンス化する際に必ず呼び出され、オブジェクトの初期化を行う
- コンストラクタ名はクラス名と完全に同じにする必要がある
- 戻り値は持たず、`void` も記述しない（`void` を書くと通常のメソッド扱いになる）
- 引数の数や型を変えることでコンストラクタのオーバーロードが可能

### 💻 重要コマンド・コード例

**ページ1（第5章 クラス定義 コンストラクタ）**

```
【修飾子】 コンストラクタ名 (引数の型1 引数名1, 引数の型2 引数名2, ...) {
    コンストラクタ内の処理
}
```

**ページ1（第5章 クラス定義 コンストラクタ）**

```
class Trainer {
    String name;
    Trainer() { // コンストラクタの定義
        name = "名無し";
    }
    Trainer(String n) { // コンストラクタのオーバーロード
        name = n;
    }
}
```

**ページ2（第5章 クラス定義 コンストラクタ）**

```
class Sample5_7 {
    public static void main(String[] args) {

        // 名無しオブジェクトをインスタンス化
        Trainer s1 = new Trainer();

        // 田中さんオブジェクトをインスタンス化
        Trainer s2 = new Trainer("田中さん");

        // 名前を表示
        System.out.println("名前：" + s1.name);
        System.out.println("名前：" + s2.name);
    }
}
```

**ページ3（第5章 クラス定義 コンストラクタ）**

```
class Car2 {
    String color;
    int num;
    double gas;
    public Car2(String c, int n, double g) {
        color = c;
        num = n;
        gas = g;
    }

    public void show() {
        System.out.println("車の色は " + color + " ナンバーは [" + num + "] 燃料は [" + gas
            + "] ");
    }
}
```

**ページ4（第5章 クラス定義 コンストラクタ）**

```
public class Sample5_8 {
    public static void main(String[] args) {
        Car2 [] cars = {new Car2("red", 100, 20.5),
                        new Car2("blue", 200, 30.5),
                        new Car2("green", 300, 40.5)};

        for(Car2 car : cars){
            car.show();
        }
    }
}
```

### 📖 重要用語の解説

| 用語 | 意味・解説 |
|---|---|
| コンストラクタ | クラスのインスタンス化時に必ず呼び出される初期化用ブロック。クラス名と同名で戻り値の型（void含む）は記述しない。 |
| コンストラクタのオーバーロード | 同じクラス内に引数の異なる複数のコンストラクタを定義すること。 |

### ✍️ 自分のメモ

> ここに分からなかった点・覚えたいことを書く

## 📘 Java Silver 対策講座 / 6-9. デフォルトコンストラクタ

> [📄 完全テキスト](../../text/java-silver/06-09-default-constructor.md) ｜ [📘 単元別ノート](../java-silver/06-09-default-constructor.md)

### 📌 単元要約

クラス内にコンストラクタが1つも記述されていない場合にコンパイル時に自動生成される「デフォルトコンストラクタ」の仕組みと注意点を学ぶ単元です。引数・処理内容が空のコンストラクタが自動補完される一方、コンストラクタを1つでも明示定義すると自動生成されなくなる点（Java Silver頻出ポイント）を押さえます。

### 📝 要点サマリー

- クラスにコンストラクタが1つも定義されていない場合、コンパイル時にデフォルトコンストラクタが自動生成される
- デフォルトコンストラクタは引数も処理内容もない（例：`Teacher(){}`）
- コンストラクタを1つでも明示的に定義すると、デフォルトコンストラクタは自動生成されない
- 引数付きコンストラクタのみ定義したクラスを `new クラス名()` で引数なしインスタンス化するとコンパイルエラーになる

### 💻 重要コマンド・コード例

**ページ1（第5章 クラス定義 デフォルトコンストラクタ）**

```
アクセス修飾子 コンストラクタ名 () { }
```

**ページ1（第5章 クラス定義 デフォルトコンストラクタ）**

```
Teacher(){}
```

### 📖 重要用語の解説

| 用語 | 意味・解説 |
|---|---|
| デフォルトコンストラクタ | クラスにコンストラクタが1つも定義されていないときに、コンパイル時に自動で用意される引数なし・処理なしのコンストラクタ。 |

### ✍️ 自分のメモ

> ここに分からなかった点・覚えたいことを書く

## 📘 Java Silver 対策講座 / 6-10. staticイニシャライザ

> [📄 完全テキスト](../../text/java-silver/06-10-static-initializer.md) ｜ [📘 単元別ノート](../java-silver/06-10-static-initializer.md)

### 📌 単元要約

クラスが初めて参照されたときに一度だけ実行される「staticイニシャライザ（静的初期化）」の構文と実行タイミングを学ぶ単元です。複数回インスタンス化しても `static { ... }` ブロックは最初の1回しか実行されないことを `TestClass` のサンプルで確認します。

### 📝 要点サマリー

- staticイニシャライザ（静的初期化）は `static { 処理; }` の形式で定義する
- クラスが初めて参照されたときに一度だけ呼び出される
- クラスの初期化前や `main()` メソッドの呼び出し前に行いたい初期化処理に使う
- 同じクラスを複数回 `new` しても、staticイニシャライザは最初の1回しか実行されない

### 💻 重要コマンド・コード例

**ページ1（第5章 クラス定義 staticイニシャライザ）**

```
static データ型 変数;
static {
    処理;
}
```

**ページ1（第5章 クラス定義 staticイニシャライザ）**

```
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

**ページ2（第5章 クラス定義 staticイニシャライザ）**

```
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

### 📖 重要用語の解説

| 用語 | 意味・解説 |
|---|---|
| staticイニシャライザ（静的初期化） | `static { ... }` で定義され、そのクラスが初めて参照されたときに一度だけ自動実行される初期化ブロック。 |

### ✍️ 自分のメモ

> ここに分からなかった点・覚えたいことを書く

## 📘 Java Silver 対策講座 / 6-11. ガベージコレクション

> [📄 完全テキスト](../../text/java-silver/06-11-garbage-collection.md) ｜ [📘 単元別ノート](../java-silver/06-11-garbage-collection.md)

### 📌 単元要約

JVM（Java仮想マシン）が不要になったオブジェクトのメモリを自動解放する「ガベージコレクション」と、それを実行する「ガベージコレクタ」の仕組みを学ぶ単元です。基本データ型と参照型のメモリ管理の違い、参照が切れたオブジェクトがGC対象になる流れ、および `System.gc()` や `Runtime.getRuntime().gc()` で実行を促す方法（ただし実行タイミングの強制制御は不可）を確認します。

### 📝 要点サマリー

- Javaのメモリ管理はJVMが行い、どこからも参照されていないオブジェクトを解放する機能をガベージコレクションという
- 参照変数に `null` を代入したり別の参照先に切り替えたりすると、元のオブジェクトへの参照が切れてGCの対象になる
- 参照が切れただけではメモリは即座に解放されず、ガベージコレクションが実行されて初めて解放される
- ガベージコレクタの実行タイミングはプログラマが強制制御できない
- `System.gc()` または `Runtime.getRuntime().gc()` でガベージコレクタの実行を「促す」ことができる（`Runtime` は `new` 不可）

### 💻 重要コマンド・コード例

**ページ1（第5章 クラス定義 ガベージコレクション）**

```
String str = new String("こんにちは");
str = null;
String name = new String("鈴木");
```

**ページ3（第5章 クラス定義 ガベージコレクション）**

```
int num = 5;
num = 10;
```

**ページ4（第5章 クラス定義 ガベージコレクション）**

```
String str1 = "こんにちは";
str1 = "Hello!!";
```

**ページ5（第5章 クラス定義 ガベージコレクション）**

```
System.gc();
```

**ページ5（第5章 クラス定義 ガベージコレクション）**

```
Runtime rt = Runtime.getRuntime();
rt.gc();
rt.totalMemory(); // JVM（Java仮想マシン）に割り当てられた合計メモリ容量を戻す
rt.freeMemory(); // JVMの空きメモリ容量を戻す
```

**ページ6（第5章 クラス定義 ガベージコレクション）**

```
public class Sample5_10 {
    public static void main(String[] args) {
        // ↓newによるインスタンス化はできない
        // Runtime rt = new Runtime();
        Runtime rt = Runtime.getRuntime();
        System.out.println("JVM free memory before running gc:" + rt.freeMemory());
        rt.gc();
        System.out.println("JVM free memory after running gc :" + rt.freeMemory());
    }
}
```

### 📖 重要用語の解説

| 用語 | 意味・解説 |
|---|---|
| ガベージコレクション（GC） | プログラム中でどこからも参照されていないオブジェクトを探し、JVMが自動的にメモリを解放する機能。 |
| ガベージコレクタ | 使われなくなったオブジェクトをメモリから解放する実行主体。実行タイミングの強制制御はできない。 |
| System.gc() | ガベージコレクタの実行を促すためのメソッド。 |
| Runtime.getRuntime() | newでインスタンス化できない Runtime クラスのインスタンスを取得するstaticメソッド。`gc()`, `totalMemory()`, `freeMemory()` 等を利用できる。 |

### ✍️ 自分のメモ

> ここに分からなかった点・覚えたいことを書く

## 📘 Java Silver 対策講座 / 6-12. finalize()メソッド

> [📄 完全テキスト](../../text/java-silver/06-12-finalize-method.md) ｜ [📘 単元別ノート](../java-silver/06-12-finalize-method.md)

### 📌 単元要約

java.lang.Objectクラスに定義されているfinalize()メソッドの役割と注意点を解説する単元。ガベージコレクタによるオブジェクト破棄寸前にJVMから呼び出されるが、実行タイミングは保証されないため、リソース解放は明示的に呼ばれるように実装すべきであることを学ぶ。

### 📝 要点サマリー

- finalize()メソッドはすべてのクラスのスーパークラスであるjava.lang.Objectクラスに `protected void finalize()` として定義されている
- ガベージコレクタによってオブジェクトが破棄される寸前にJVMから呼び出される
- オーバーライドする際はスーパークラスの `super.finalize();` を呼び出してからクリーンアップ処理を記述する
- 厳密な実行タイミングは保証されず制御できないため、リソース解放処理はfinalize()のみに頼らず明示的に呼ばれるよう実装すべきである

### 💻 重要コマンド・コード例

**ページ1（第5章 クラス定義 - finalize()メソッド）**

```
protected void finalize()
```

**ページ1（第5章 クラス定義 - finalize()メソッド）**

```
protected void finalize() {
  super.finalize();
  // ここからクリーンアップ用コードが続く
}
```

### 📖 重要用語の解説

| 用語 | 意味・解説 |
|---|---|
| finalize()メソッド | java.lang.Objectクラスに定義され、ガベージコレクタによるオブジェクト破棄寸前にJVMが呼び出すメソッド。 |
| java.lang.Object | Javaにおけるすべてのクラスのスーパークラス。 |
| super.finalize() | finalize()をオーバーライドした際にスーパークラスのfinalize()を安全に呼び出す記述。 |

### ✍️ 自分のメモ

> ここに分からなかった点・覚えたいことを書く

## 📘 Java Silver 対策講座 / 6-13. 基本データ型と参照型の違い

> [📄 完全テキスト](../../text/java-silver/06-13-primitive-vs-reference-types.md) ｜ [📘 単元別ノート](../java-silver/06-13-primitive-vs-reference-types.md)

### 📌 単元要約

メソッドの引数や戻り値として基本データ型とオブジェクト参照型を渡した際の挙動の違いを学ぶ単元。基本データ型は値のコピーが渡されるため呼び出し側に影響しないが、配列などのオブジェクト参照型は参照が渡されるため要素の変更が呼び出し側にも反映されること（およびString型は不変のため呼び出し側が変わらないこと）をサンプルコードと実行結果で確認する。

### 📝 要点サマリー

- 基本データ型をメソッドに渡すと「値のコピー」が渡されるため、メソッド内で変更しても呼び出し側の変数は変わらない
- 配列などのオブジェクト参照型を渡すと「オブジェクトへの参照」が渡されるため、メソッド内で要素を変更すると呼び出し側にも反映される
- String型は参照型だが、メソッド内で `str += 30;` のように再代入すると新しい文字列オブジェクトを参照するため、呼び出し側の値は元のまま（"20"）になる

### 💻 重要コマンド・コード例

**ページ1（第5章 クラス定義 - 引数と戻り値での基本データ型とオブジェクト参照型の違い）**

```
class RefTest {
    void metTest1(int num) {
        num += 30;
        System.out.println("int型定義側は " + num);
    }
    void metTest2(int[] array) {
        array[0] += 30;
        System.out.println("配列定義側は " + array[0]);
    }
    void metTest3(String str) {
        str += 30;
        System.out.println("String型定義側は" + str);
    }
}
```

**ページ2（第5章 クラス定義 - 基本データ型と参照型の違い（Sample5_11.java 続き））**

```
public class Sample5_11 {
    public static void main(String[] args) {
        int num = 20;
        int[] array = {20, 40}; // 配列はオブジェクト参照型
        String str = "20"; // String型も参照型
        RefTest obj = new RefTest();

        obj.metTest1(num);
        System.out.println("int型呼び出し側は " + num);
        obj.metTest2(array);
        System.out.println("配列呼び出し側は " + array[0]);
        obj.metTest3(str);
        System.out.println("String型呼び出し側は" + str);
    }
}
```

**ページ3（第5章 クラス定義 - 基本データ型と参照型の違い（実行結果））**

```
int型定義側は 50
int型呼び出し側は 20
配列定義側は 50
配列呼び出し側は 50
String型定義側は2030
String型呼び出し側は20
```

### 📖 重要用語の解説

| 用語 | 意味・解説 |
|---|---|
| 基本データ型（値渡し） | intなどのプリミティブ型。メソッドへ渡す際は値のコピーが渡される。 |
| オブジェクト参照型 | 配列やクラスインスタンスなどの型。メソッドへ渡す際はオブジェクトへの参照（アドレス情報）が渡される。 |

### ✍️ 自分のメモ

> ここに分からなかった点・覚えたいことを書く

## 📘 Java Silver 対策講座 / 6-14. アクセス制御

> [📄 完全テキスト](../../text/java-silver/06-14-access-control.md) ｜ [📘 単元別ノート](../java-silver/06-14-access-control.md)

### 📌 単元要約

クラスの変数やメソッドの公開・非公開を制御する「アクセス制御」と4種類のアクセス修飾子（public, protected, 指定なし/デフォルト, private）のアクセス可能範囲を学ぶ単元。トップレベルクラスに指定できるのはpublicとデフォルトのみであること、および別パッケージのサブクラスからprotectedへアクセスできることを図解とコード例で確認する。

### 📝 要点サマリー

- アクセス制限の弱い順に `public` → `protected` → 指定なし（デフォルト） → `private`
- クラス宣言（トップレベル）に付けられるのは `public` と指定なし（デフォルト）のみ（`protected` と `private` は不可）
- `protected` は同一クラス内・同一パッケージ内・別パッケージのサブクラスからアクセス可能
- 指定なし（デフォルト）は同一クラス内と同一パッケージ内からアクセス可能
- `private` は同一クラス内のみアクセス可能で、外部から直接参照するとコンパイルエラーになる

### 💻 重要コマンド・コード例

**ページ3（第5章 クラス定義 - アクセス修飾子使用例（Sample5_12.java））**

```
class WorkAc {
    private int a;
    int b;
    public void met(int a, int b) {
        this.a = a;
        this.b = b;
        System.out.println("a= " + this.a + " b= " + this.b);
    }
    public void show() {
        System.out.println("a= " + this.a + " b= " + this.b);
    }
}
class Sample5_12 {
    public static void main(String[] args) {
        WorkAc w1 = new WorkAc();

        System.out.println("--- aに3を代入、bに13を代入 ---");
        w1.met(3, 13);
```

**ページ4（第5章 クラス定義 - アクセス修飾子使用例（続き・実行結果））**

```
// w1.a = 2 ; コンパイルエラー（アクセス不可能）
        System.out.println("--- bに4を代入 ---");
        w1.b = 4; // 代入可能
        w1.show();
    }
}
```

**ページ4（第5章 クラス定義 - アクセス修飾子使用例（続き・実行結果））**

```
--- aに3を代入、bに13を代入 ---
a= 3 b= 13
--- bに4を代入 ---
a= 3 b= 4
```

### 📖 重要用語の解説

| 用語 | 意味・解説 |
|---|---|
| アクセス修飾子 | クラス・メンバ変数・メソッド・コンストラクタの公開範囲を制御する修飾子（public, protected, デフォルト, private）。 |
| public | アクセスを制限しない修飾子。どこからでもアクセス可能。 |
| protected | 同一クラス内・同一パッケージ内・サブクラスからアクセス可能な修飾子。 |
| 指定なし（デフォルト） | アクセス修飾子を省略した状態。同一クラス内・同一パッケージ内からアクセス可能。 |
| private | 同一クラス内のみアクセス可能な最も制限の強い修飾子。 |

### ✍️ 自分のメモ

> ここに分からなかった点・覚えたいことを書く

## 📘 Java Silver 対策講座 / 6-15. Javaパッケージ

> [📄 完全テキスト](../../text/java-silver/06-15-java-packages.md) ｜ [📘 単元別ノート](../java-silver/06-15-java-packages.md)

### 📌 単元要約

クラス名の衝突を防ぐJavaの「パッケージ」と `package` 文の記述ルール、およびパッケージ化されたクラスのコンパイルと実行手順を学ぶ単元。`package` 文はソースファイルの先頭（空白行・コメントの直後可）に記述し、コンパイル時はディレクトリ区切り（`\`）、実行時はピリオド区切り（`.`）でパッケージ階層の最上層が見える場所から指定することを解説する。

### 📝 要点サマリー

- パッケージは同名クラスの衝突を防ぐ仕組みで、`package パッケージ名;` で宣言する（未宣言時は無名パッケージ）
- `package` 文はソースファイルの先頭に記述する（空白行とコメントのみ前に書ける）
- パッケージのスコープはソースファイル全体であり、同じファイル内の全クラス・インタフェースに適用される
- コンパイル時はパッケージ最上層が見える場所から `javac jp\ssie\Sample5_13.java` のようにパス区切りで指定する
- 実行時はパッケージ最上層が見える場所から `java jp.ssie.Sample5_13` のようにピリオド区切りで指定する

### 💻 重要コマンド・コード例

**ページ1（第5章 クラス定義 - Javaパッケージ）**

```
package パッケージ名;
class クラス名 {・・・}
```

**ページ2（第5章 クラス定義 - Javaパッケージ（パッケージ化の利用例 Sample5_13.java））**

```
package jp.ssie;

class Staff {
    void print() {
        System.out.println("パッケージサンプル");
    }
}

class Sample5_13 {
    public static void main(String[] args) {
        Staff s1 = new Staff();
        s1.print();
    }
}
```

**ページ3（第5章 クラス定義 - Javaパッケージ（コンパイル方法））**

```
C:\ocjp>javac Sample5_13.java
C:\ocjp>java Sample5_13
エラー: メイン・クラスSample5_13が見つからなかったかロードできませんでした
```

**ページ3（第5章 クラス定義 - Javaパッケージ（コンパイル方法））**

```
C:\ocjp>javac jp\ssie\Sample5_13.java
```

**ページ4（第5章 クラス定義 - Javaパッケージ（実行方法））**

```
C:\ocjp>java jp.ssie.Sample5_13
パッケージサンプル
```

**ページ5（第5章 クラス定義 - Javaパッケージ（図5-14 コンパイルと実行までの流れ））**

```
C:\ocjp>java jp.ssie.Sample5_13
```

### 📖 重要用語の解説

| 用語 | 意味・解説 |
|---|---|
| パッケージ / パッケージ化 | クラス名の衝突を防ぐためにクラスを名前空間（ディレクトリ階層）でまとめる仕組み。 |
| package文 | ソースファイルの先頭に `package jp.ssie;` のように記述し、所属パッケージを宣言する文。 |
| 無名パッケージ | package文を記述しなかった場合にクラスが属する名前のないパッケージ。 |

### ✍️ 自分のメモ

> ここに分からなかった点・覚えたいことを書く

## 📘 Java Silver 対策講座 / 6-16. import文

> [📄 完全テキスト](../../text/java-silver/06-16-import-statement.md) ｜ [📘 単元別ノート](../java-silver/06-16-import-statement.md)

### 📌 単元要約

別パッケージに属するクラスを利用するための `import` 文の構文とルール、および `import` を使わずにクラスを指定する「完全修飾名」を学ぶ単元。`package` 文と併用する際の記述順序（`package` が先）や、利用される側のクラス・メソッドに `public` 修飾子が必要であることを確認する。

### 📝 要点サマリー

- `import パッケージ名.クラス名;`（または `import パッケージ名.*;`）で別パッケージのクラスを利用できる
- `package` 文と `import` 文を併用する場合は、必ず `package` 文を先に記述する
- 別パッケージから利用される側のクラスやメソッドは `public` でないと参照できない
- `jp.ssie.Pack` のようにパッケージ名からクラス名までを全て書く「完全修飾名」を使えば `import` 文なしで利用でき、同名クラスの衝突も防げる

### 💻 重要コマンド・コード例

**ページ1（第5章 クラス定義 - import文）**

```
import パッケージ名.クラス名;
```

**ページ1（第5章 クラス定義 - import文）**

```
// 利用される側のクラス
package jp.ssie;

public class Pack {
    public void print() {
        System.out.println("パッケージサンプル");
    }
}
```

**ページ2（第5章 クラス定義 - import文使用例（Sample5_14.java））**

```
// 利用する側のクラス
import jp.ssie.Pack;

public class Sample5_14 {
    public static void main(String[] args) {
        Pack pack = new Pack();
        pack.print();
    }
}
```

**ページ2（第5章 クラス定義 - import文使用例（Sample5_14.java））**

```
C:\>cd C:\ocjp
C:\ocjp>javac jp\ssie\Pack.java
C:\ocjp>javac Sample5_14.java
C:\ocjp>java Sample5_14
パッケージサンプル
```

**ページ3（第5章 クラス定義 - import文（完全修飾名 Sample5_15.java））**

```
// 利用する側のクラス2
public class Sample5_15 {
    public static void main(String[] args) {
        jp.ssie.Pack pack = new jp.ssie.Pack();
        pack.print();
    }
}
```

**ページ3（第5章 クラス定義 - import文（完全修飾名 Sample5_15.java））**

```
C:\ocjp>javac Sample5_15.java
C:\ocjp>java Sample5_15
パッケージサンプル
```

### 📖 重要用語の解説

| 用語 | 意味・解説 |
|---|---|
| import文 | 異なるパッケージ内のクラスを利用するために記述する文。`*` でパッケージ内の全クラスを指定可能。 |
| 完全修飾名 | `jp.ssie.Pack` のようにパッケージ名からクラス名まで全て記述する名称。同名クラスの衝突回避に有効。 |

### ✍️ 自分のメモ

> ここに分からなかった点・覚えたいことを書く

## 📘 Java Silver 対策講座 / 6-17. Javaの主なパッケージ

> [📄 完全テキスト](../../text/java-silver/06-17-major-java-packages.md) ｜ [📘 単元別ノート](../java-silver/06-17-major-java-packages.md)

### 📌 単元要約

Javaがクラスライブラリとして標準提供している代表的な6つのパッケージ（java.lang, java.awt, javax.swing, java.io, java.net, java.util）の役割と主なクラスを一覧で学ぶ単元。特に `java.lang` パッケージは基本パッケージのため `import` 文なしで利用できる点が重要。

### 📝 要点サマリー

- `java.lang` は基本パッケージであり、`import` 文を記述しなくても `String`, `Math`, `Integer` 等を使用できる
- `java.util` には `ArrayList`, `HashSet`, `Vector` などのコレクションフレームワークやユーティリティクラスが含まれる
- `java.io` はファイルやデータストリームの入出力、`java.net` はネットワーク、`java.awt` / `javax.swing` はGUIコンポーネントを提供する

### 💻 重要コマンド・コード例

（コード例なし）

### 📖 重要用語の解説

| 用語 | 意味・解説 |
|---|---|
| java.lang | Javaの基本クラス（String, Math, Integer等）を提供するパッケージ。import文なしで使用可能。 |
| java.util | コレクション（ArrayList, HashSet等）やユーティリティクラスを提供するパッケージ。 |
| java.io | データストリーム、直列化、ファイル入出力（File, PrintWriter, BufferedWriter等）を提供するパッケージ。 |
| java.net | ネットワークアプリケーション用クラス（Socket, ServerSocket, URL等）を提供するパッケージ。 |

### ✍️ 自分のメモ

> ここに分からなかった点・覚えたいことを書く

## 📘 Java Silver 対策講座 / 6-18. -dオプション

> [📄 完全テキスト](../../text/java-silver/06-18-d-option.md) ｜ [📘 単元別ノート](../java-silver/06-18-d-option.md)

### 📌 単元要約

`javac` コマンドの `-d` オプションを使って、クラスファイルの出力先を指定すると同時にパッケージ階層に対応するディレクトリを自動生成する方法を学ぶ単元。相対パス・絶対パスの両方が使え、`.`（カレントディレクトリ）を指定する実例（`javac -d . Sample5_16.java`）を確認する。

### 📝 要点サマリー

- `javac -d [生成場所] [ソースファイル名]` でクラスファイルの出力先を指定できる
- `-d` オプションを使うと、パッケージ宣言に応じたディレクトリ階層もコンパイル時に自動作成される
- 生成場所は相対パス・絶対パスのどちらでも指定可能で、`.` はカレントディレクトリ（現在の作業ディレクトリ）を表す

### 💻 重要コマンド・コード例

**ページ1（第5章 クラス定義 - 基本コマンド（-dオプション））**

```
javac -d [ クラスファイルの生成場所 ] [ コンパイル対象のソースファイル名 ]
```

**ページ1（第5章 クラス定義 - 基本コマンド（-dオプション））**

```
package jp.ssie;
public class Sample5_16 {
    public static void main(String[] args) {
        System.out.println("-dオプションの使用例");
    }
}
```

**ページ2（第5章 クラス定義 - -dオプション（コンパイル実行例））**

```
C:\ocjp>javac -d . Sample5_16.java
```

### 📖 重要用語の解説

| 用語 | 意味・解説 |
|---|---|
| javac -d オプション | クラスファイルの生成場所を指定し、パッケージ名に応じたディレクトリ階層も自動生成するコンパイルオプション。 |
| カレントディレクトリ（.） | 現在作業を行っているディレクトリ。相対パスの基準となる。 |

### ✍️ 自分のメモ

> ここに分からなかった点・覚えたいことを書く

## 📘 Java Silver 対策講座 / 6-19. まとめ

> [📄 完全テキスト](../../text/java-silver/06-19-summary.md) ｜ [📘 単元別ノート](../java-silver/06-19-summary.md)

### 📌 単元要約

第5章「クラス定義」（第4回・第6回相当）の総まとめ。具象クラス、3種類の変数、メソッド、インスタンス化、変数スコープ、コンストラクタ、staticイニシャライザ、ガベージコレクション／ガベージコレクタ、finalize()、アクセス制御、パッケージ、インポート、`-d` オプションの要点を一覧で振り返る。

### 📝 要点サマリー

- 変数は「インスタンス変数（フィールド変数）」「static変数」「ローカル変数」の3種類があり、宣言場所によりスコープが決まる
- インスタンス化は `new` キーワードで行い、初期化はクラス名と同名のコンストラクタで行う
- ガベージコレクションは解放対象オブジェクトを探す仕組み、ガベージコレクタは実際にメモリ解放を行う機構
- アクセス制御は `public` / `protected` / 指定なし / `private` の4段階で、パッケージ・インポート・`-d` オプションと組み合わせてクラスを管理する

### 💻 重要コマンド・コード例

（コード例なし）

### 📖 重要用語の解説

| 用語 | 意味・解説 |
|---|---|
| 具象クラス | オブジェクト（インスタンス）を生成することができるクラス。 |
| コンストラクタ | インスタンス化したオブジェクトの初期化を行う処理。クラス名と同じ名前でなければならない。 |
| staticイニシャライザ | 実行時に一度だけ呼び出される静的初期化処理。 |
| ガベージコレクション / ガベージコレクタ | メモリ解放のために不要オブジェクトを探すこと（コレクション）と、実際に解放すること（コレクタ）。 |

### ✍️ 自分のメモ

> ここに分からなかった点・覚えたいことを書く
