# 📘 Java Silver 対策講座 / 7-12. オブジェクト参照型の型変換 勉強ノート

> [📄 完全テキスト](../../text/java-silver/07-12-reference-type-conversion.md) ｜ [📝 確認問題](../../quiz/java-silver-quiz.md) ｜ [第8回まとめ](../by-lesson/lesson-08.md)

## ✅ 学習成果チェックリスト（シラバス）

- [ ] インタフェースの特徴を説明できること。
- [ ] 基本データ型およびオブジェクト参照型の型変換を把握すること。

## 📌 単元要約

オブジェクト参照型の暗黙的な型変換（アップキャスト）は、サブクラスからスーパークラス、または実装クラスからインタフェースの方向で行われます。代入時やメソッドの引数渡しで利用でき、オーバーライドされたメソッドはサブクラス側が優先して呼ばれますが、スーパークラスやインタフェースに定義されていない独自メソッドは呼び出せません。

## 📝 要点サマリー

- 参照型の型変換には、変数型とオブジェクト間に継承関係または実現（実装）関係が必要
- サブクラス→スーパークラス、実装クラス→インタフェースへの変換は暗黙的に行われる
- 暗黙的型変換後の変数からは、スーパークラス／インタフェースにないサブクラス独自メソッドは呼び出せない
- メソッドがオーバーライドされている場合は、サブクラス側のメソッドが優先して呼び出される

## 💻 重要コマンド・コード例

**ページ1（オブジェクト参照型の型変換（継承関係））**

```
class superclass{ method(引数){} }
class subclass extends superclass{}
superclass sub = new subclass();
method(new subclass()); // void method(superclass superI){}
```

**ページ2（オブジェクト参照型の型変換（実装関係））**

```
interface インタフェース1 {}
class 実装クラス implements インタフェース1 {}
インタフェース1 w1 = new 実装クラス();
Met(new 実装クラス()); // void Met(インタフェース1 W1) {}
```

**ページ3（参照型の暗黙的型変換の使用例（Sample6_14.java））**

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

## 📖 重要用語の解説

| 用語 | 意味・解説 |
|---|---|
| 参照型の暗黙的な型変換 | サブクラスのインスタンスをスーパークラス型変数へ、実装クラスのインスタンスをインタフェース型変数へ自動変換すること。 |
| 実現関係（実装関係） | クラスが implements でインタフェースを実装している関係。 |

## ✍️ 自分のメモ

> ここに分からなかった点・覚えたいことを書く
