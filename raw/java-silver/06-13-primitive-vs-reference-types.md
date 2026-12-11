# 6-13. 基本データ型と参照型の違い

- **教材**: Java Silver 対策講座
- **スライド数**: 3枚

## 要約

メソッドの引数や戻り値として基本データ型とオブジェクト参照型を渡した際の挙動の違いを学ぶ単元。基本データ型は値のコピーが渡されるため呼び出し側に影響しないが、配列などのオブジェクト参照型は参照が渡されるため要素の変更が呼び出し側にも反映されること（およびString型は不変のため呼び出し側が変わらないこと）をサンプルコードと実行結果で確認する。

---

## P1-P3. 引数と戻り値での基本データ型とオブジェクト参照型の違い

メソッドの引数と戻り値には、基本データ型とオブジェクト参照型のどちらも渡すことができますが、値の扱われ方に大きく違いがあります。基本データ型の値は**コピー**が渡され、オブジェクト参照型の値は**オブジェクトへの参照**が渡されます。

### Sample5_11.java

```java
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

### 実行結果

```text
int型定義側は 50
int型呼び出し側は 20
配列定義側は 50
配列呼び出し側は 50
String型定義側は2030
String型呼び出し側は20
```
