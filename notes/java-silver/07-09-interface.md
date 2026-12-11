# 📘 Java Silver 対策講座 / 7-9. インタフェース 勉強ノート

> [📄 完全テキスト](../../text/java-silver/07-09-interface.md) ｜ [📝 確認問題](../../quiz/java-silver-quiz.md) ｜ [第8回まとめ](../by-lesson/lesson-08.md)

## ✅ 学習成果チェックリスト（シラバス）

- [ ] インタフェースの特徴を説明できること。
- [ ] 基本データ型およびオブジェクト参照型の型変換を把握すること。

## 📌 単元要約

インタフェースは公開する操作の仕様を定義する仕組みで、interfaceキーワードで宣言し、implementsでクラスに実装（複数実装可）します。変数は暗黙的にpublic static final（定数）、メソッドは暗黙的にpublic abstractとなり、実装クラスでは必ずpublicを付けてすべてオーバーライドします。また、インタフェース同士はextendsで複数継承でき、Java SE 8以降はデフォルトメソッドとstaticメソッドも定義できます。

## 📝 要点サマリー

- インタフェースは公開されている操作の仕様をまとめたもので、インスタンス化できない
- インタフェース内の変数は暗黙的に public static final が付与される定数であり、宣言時の初期化が必須
- インタフェース内の抽象メソッドは暗黙的に public abstract が付与される
- 実装クラスは implements キーワードで複数実装でき、すべての抽象メソッドを必ず public でオーバーライドする必要がある
- インタフェース同士は extends キーワードで複数継承できる（例: interface C extends A, B {}）
- Java SE 8以降、デフォルトメソッド（default、publicのみ・Objectのequals/hashCode/toStringは不可）とstaticメソッド（public/privateのみ・protected不可）が定義できる

## 💻 重要コマンド・コード例

**ページ2（インタフェースの宣言と変数（定数））**

```
interface MyInterface { // インタフェース
    int a; // 初期化していないためコンパイルエラーになります。
    int b = 10; // b〜fはコンパイルできます。
    public int c = 20;
    static int d = 30;
    final int e = 40;
    public static final int f = 50;
}
```

**ページ3（インタフェースのメソッドと実装（implements））**

```
class クラス名 implements インタフェース名1, インタフェース名2 {}
```

**ページ4（インタフェースの継承）**

```
interface C extends A, B { }
```

**ページ5（インタフェースの使用例（Sample6_11.java 前半））**

```
interface MyInterface { // スーパーインタフェース
    int a = 10;
    public void getComment();
}
interface SubInterface extends MyInterface { // サブインタフェース
    int getSum();
}
// サブインタフェースを実装するとスーパーインタフェースも実装される
class C implements SubInterface {
    public void getComment() {
        System.out.println("スーパーインタフェースを実装する");
    }
    public int getSum() {
        return (a + 5);
    }
}
```

**ページ6（インタフェースの使用例（Sample6_11.java 後半・実行結果））**

```
public class Sample6_11 {
    public static void main(String[] args) {
        C c1 = new C();
        c1.getComment(); // スーパーインタフェース実装
        System.out.println(c1.getSum()); // サブインタフェース実装
    }
}
```

**ページ7（インタフェースの追加仕様（Java SE 8以降））**

```
default void method() { }
```

## 📖 重要用語の解説

| 用語 | 意味・解説 |
|---|---|
| interface | 操作の仕様を定義するインタフェースを宣言するためのキーワード。 |
| implements | クラスがインタフェースを実装する際に使うキーワード。カンマ区切りで複数指定できる。 |
| 実装クラス | インタフェースをimplementsで実装するクラス。具象クラスの場合はすべての抽象メソッドをpublicでオーバーライドする。 |
| デフォルトメソッド (default) | Java SE 8からインタフェースに定義できるようになった処理本体を持つ具象メソッド。修飾子はpublicのみ。 |
| インタフェースのstaticメソッド | Java SE 8からインタフェースに定義できるstaticメソッド。アクセス修飾子はpublicとprivateのみ指定可能（protectedは不可）。 |

## ✍️ 自分のメモ

> ここに分からなかった点・覚えたいことを書く
