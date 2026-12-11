# Java Silver 対策講座 / 7-12. オブジェクト参照型の型変換

- **教科書**: Java Silver 対策講座
- **シラバス区分**: JavaSilver対策講座
- **対応回次**: 第8回
- **ページ数**: 3 ページ
- **取得日時**: 2026-12-10T07:20:04.936Z
- **URL**: https://app.bookns.jp/
- **学習リンク**: [📘 単元勉強ノート](../../notes/java-silver/07-12-reference-type-conversion.md) ｜ [📝 確認問題](../../quiz/java-silver-quiz.md)

## 📌 単元の概要

オブジェクト参照型の暗黙的な型変換（アップキャスト）は、サブクラスからスーパークラス、または実装クラスからインタフェースの方向で行われます。代入時やメソッドの引数渡しで利用でき、オーバーライドされたメソッドはサブクラス側が優先して呼ばれますが、スーパークラスやインタフェースに定義されていない独自メソッドは呼び出せません。

---

## 7-12. オブジェクト参照型の型変換

### ページ 1：オブジェクト参照型の型変換（継承関係）

■オブジェクト参照型の型変換
参照型の型変換の場合では、宣言している変数の型とデータであるオブジェクト間に継承関係もしくは実現関係であることが必要です。
なお、参照型の暗黙的な型変換は、インタフェースまたはスーパークラスにないメソッドを呼び出すことができません。
また、メソッドがオーバーライドされている場合は、サブクラス側のメソッドが優先されて呼び出されます。

[図解] 「サブクラス → スーパークラス」「実装クラス → インタフェース」の上向き矢印に「暗黙的な変換」と示された関係図。

まず、継承関係の構文は以下の通りです。
スーパークラス名 変数名 = サブクラスのオブジェクト;

それぞれのクラスがあります。
class superclass{ method(引数){} }
class subclass extends superclass{}

代入時の型変換は
superclass sub = new subclass();

メソッド呼び出し時に型変換は
method(new subclass());    void method(superclass superI){}

```
class superclass{ method(引数){} }
class subclass extends superclass{}
superclass sub = new subclass();
method(new subclass()); // void method(superclass superI){}
```

### ページ 2：オブジェクト参照型の型変換（実装関係）

■オブジェクト参照型の型変換
次に実装関係の型変換の構文は、以下の通りとなります。

インタフェース名 変数名 = インタフェースを実装したオブジェクト;

継承関係と同様に記述します。
interface インタフェース1 {・・・}
class 実装クラス implements インタフェース1 {・・・}

代入時の型変換は
インタフェース1 w1 = new 実装クラス();

メソッド呼び出し時の型変換は
Met(new 実装クラス());    void Met(インタフェース1 W1) {・・・}

```
interface インタフェース1 {}
class 実装クラス implements インタフェース1 {}
インタフェース1 w1 = new 実装クラス();
Met(new 実装クラス()); // void Met(インタフェース1 W1) {}
```

### ページ 3：参照型の暗黙的型変換の使用例（Sample6_14.java）

参照型の暗黙的型変換の使用例(Sample6_14.java)
抽象クラス School を継承した Students のインスタンスを School 型の変数 s1 に代入し、setName() とオーバーライドされた getName() を呼び出す例。

○ Sample6_14.javaの実行結果
名前 ： 山田

```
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

