# 6-14. アクセス制御

- **教材**: Java Silver 対策講座
- **スライド数**: 4枚

## 要約

クラスの変数やメソッドの公開・非公開を制御する「アクセス制御」と4種類のアクセス修飾子（public, protected, 指定なし/デフォルト, private）のアクセス可能範囲を学ぶ単元。トップレベルクラスに指定できるのはpublicとデフォルトのみであること、および別パッケージのサブクラスからprotectedへアクセスできることを図解とコード例で確認する。

---

## P1-P2. アクセス制御とアクセス修飾子

| アクセスレベル | クラス | メンバ変数 | メソッド | コンストラクタ | 意味 |
| --- | :---: | :---: | :---: | :---: | --- |
| `public` | ○ | ○ | ○ | ○ | アクセスを制限しません |
| `protected` | × | ○ | ○ | ○ | 同一クラス内、同一パッケージ内、サブクラスからアクセス可能 |
| 指定なし（デフォルト） | ○ | ○ | ○ | ○ | 同一クラス内、同一パッケージからアクセス可能 |
| `private` | × | ○ | ○ | ○ | 同一クラス内のみアクセス可能 |

- **[図解]** 図5-13 アクセス制御：同一パッケージの他クラスからはデフォルト・`protected`・`public` にアクセス可能。別パッケージの他クラスからは `public` のみ、別パッケージのサブクラスからは `protected` と `public` にアクセス可能。

## P3-P4. アクセス修飾子使用例（Sample5_12.java）

```java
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
        // w1.a = 2 ; コンパイルエラー（アクセス不可能）
        System.out.println("--- bに4を代入 ---");
        w1.b = 4; // 代入可能
        w1.show();
    }
}
```

### 実行結果
```text
--- aに3を代入、bに13を代入 ---
a= 3 b= 13
--- bに4を代入 ---
a= 3 b= 4
```
