# Java Silver 対策講座 / 6-16. import文

- **教科書**: Java Silver 対策講座
- **シラバス区分**: JavaSilver対策講座
- **対応回次**: 第6回
- **ページ数**: 3 ページ
- **取得日時**: 2026-12-10T07:14:31.466Z
- **URL**: https://app.bookns.jp/
- **学習リンク**: [📘 単元勉強ノート](../../notes/java-silver/06-16-import-statement.md) ｜ [📝 確認問題](../../quiz/java-silver-quiz.md)

## 📌 単元の概要

別パッケージに属するクラスを利用するための `import` 文の構文とルール、および `import` を使わずにクラスを指定する「完全修飾名」を学ぶ単元。`package` 文と併用する際の記述順序（`package` が先）や、利用される側のクラス・メソッドに `public` 修飾子が必要であることを確認する。

---

## 6-16. import文

### ページ 1：第5章 クラス定義 - import文

■ import文
import文は、あるクラスが自分と所属が異なるパッケージ内のクラスを利用する際に使用します。
import文の構文は、以下の通りとなります。

クラス名の部分を、「*」（アスタリスク）で指定することにより利用したクラスだけでなく、そのパッケージ内の他のクラスも利用できるようになります。import文は、複数指定することが可能です。
なお、import文をpackage文と一緒に使用する場合、package文を先に記述します。
import文を使用する場合は、利用される側のクラスやメソッドのアクセス修飾子が、publicでないと参照することができません。

import文使用例(Pack.java)

```
import パッケージ名.クラス名;
```

```
// 利用される側のクラス
package jp.ssie;

public class Pack {
    public void print() {
        System.out.println("パッケージサンプル");
    }
}
```

### ページ 2：第5章 クラス定義 - import文使用例（Sample5_14.java）

import文使用例(Sample5_14.java)
`import jp.ssie.Pack;` を記述して別パッケージの `Pack` クラスを利用する例と実行結果。

○ Sample5_14.javaの実行結果
C:\>cd C:\ocjp
C:\ocjp>javac jp\ssie\Pack.java
C:\ocjp>javac Sample5_14.java
C:\ocjp>java Sample5_14
パッケージサンプル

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

```
C:\>cd C:\ocjp
C:\ocjp>javac jp\ssie\Pack.java
C:\ocjp>javac Sample5_14.java
C:\ocjp>java Sample5_14
パッケージサンプル
```

### ページ 3：第5章 クラス定義 - import文（完全修飾名 Sample5_15.java）

import文を使用しなくとも他パッケージのクラスは利用可能です。
以下のように利用されるクラス名を完全修飾名と置き換えることで利用することができます。
完全修飾名とは、import文をパッケージ名からクラス名まで全て書くことです。import宣言する際、同じクラス名を同時にimportしてはいけません。それを防ぐのに用いられるのが完全修飾名です。

import文使用例2(Sample5_15.java)

○ Sample5_15.javaの実行結果
C:\ocjp>javac Sample5_15.java
C:\ocjp>java Sample5_15
パッケージサンプル

```
// 利用する側のクラス2
public class Sample5_15 {
    public static void main(String[] args) {
        jp.ssie.Pack pack = new jp.ssie.Pack();
        pack.print();
    }
}
```

```
C:\ocjp>javac Sample5_15.java
C:\ocjp>java Sample5_15
パッケージサンプル
```

