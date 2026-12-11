# Java Silver 対策講座 / 6-13. 基本データ型と参照型の違い

- **教科書**: Java Silver 対策講座
- **シラバス区分**: JavaSilver対策講座
- **対応回次**: 第6回
- **ページ数**: 3 ページ
- **取得日時**: 2026-12-10T07:13:14.230Z
- **URL**: https://app.bookns.jp/
- **学習リンク**: [📘 単元勉強ノート](../../notes/java-silver/06-13-primitive-vs-reference-types.md) ｜ [📝 確認問題](../../quiz/java-silver-quiz.md)

## 📌 単元の概要

メソッドの引数や戻り値として基本データ型とオブジェクト参照型を渡した際の挙動の違いを学ぶ単元。基本データ型は値のコピーが渡されるため呼び出し側に影響しないが、配列などのオブジェクト参照型は参照が渡されるため要素の変更が呼び出し側にも反映されること（およびString型は不変のため呼び出し側が変わらないこと）をサンプルコードと実行結果で確認する。

---

## 6-13. 基本データ型と参照型の違い

### ページ 1：第5章 クラス定義 - 引数と戻り値での基本データ型とオブジェクト参照型の違い

■ 引数と戻り値での基本データ型とオブジェクト参照型の違い
メソッドの引数と戻り値には、基本データ型とオブジェクト参照型のどちらも渡すことができますが、値の扱われ方に大きく違いがあります。基本データ型の値はコピーが渡され、オブジェクト参照型の値は、オブジェクトへの参照が渡されます。
メソッドの引数に基本データ型を渡した場合、メソッドの定義側にて引数の値の変更を行っても、呼び出した側の変数の値は変わりません。ですが、オブジェクト参照型のデータを渡した場合は、メソッドの定義側にて引数の値の変更を行うと、呼び出した側の変数の値も変更されます。

基本データ型と参照型の違い(Sample5_11.java)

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

### ページ 2：第5章 クラス定義 - 基本データ型と参照型の違い（Sample5_11.java 続き）

Sample5_11クラスのmainメソッド。int型変数 `num`、配列（オブジェクト参照型）`array`、String型（参照型）`str` をそれぞれ `RefTest` の各メソッドへ渡し、呼び出し側の値の変化を確認するコード。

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

### ページ 3：第5章 クラス定義 - 基本データ型と参照型の違い（実行結果）

○ Sample5_11.javaの実行結果
int型定義側は 50
int型呼び出し側は 20
配列定義側は 50
配列呼び出し側は 50
String型定義側は2030
String型呼び出し側は20

```
int型定義側は 50
int型呼び出し側は 20
配列定義側は 50
配列呼び出し側は 50
String型定義側は2030
String型呼び出し側は20
```

