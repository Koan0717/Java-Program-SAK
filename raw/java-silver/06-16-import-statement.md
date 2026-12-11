# 6-16. import文

- **教材**: Java Silver 対策講座
- **スライド数**: 3枚

## 要約

別パッケージに属するクラスを利用するための `import` 文の構文とルール、および `import` を使わずにクラスを指定する「完全修飾名」を学ぶ単元。`package` 文と併用する際の記述順序（`package` が先）や、利用される側のクラス・メソッドに `public` 修飾子が必要であることを確認する。

---

## P1-P2. import文の構文と使用例

```java
import パッケージ名.クラス名;
```

- クラス名に `*` を指定するとパッケージ内の他クラスも利用可能。複数指定可。
- `package` 文と一緒に使う場合は **`package` 文を先に記述**する。
- 利用される側のクラス・メソッドは `public` でないと参照できない。

```java
// Pack.java（利用される側）
package jp.ssie;

public class Pack {
    public void print() {
        System.out.println("パッケージサンプル");
    }
}
```

```java
// Sample5_14.java（利用する側）
import jp.ssie.Pack;

public class Sample5_14 {
    public static void main(String[] args) {
        Pack pack = new Pack();
        pack.print();
    }
}
```

## P3. 完全修飾名（Sample5_15.java）

パッケージ名からクラス名まで全て書く**完全修飾名**を使えば、`import` 文なしで利用でき、同名クラスの衝突も防げます。

```java
public class Sample5_15 {
    public static void main(String[] args) {
        jp.ssie.Pack pack = new jp.ssie.Pack();
        pack.print();
    }
}
```
