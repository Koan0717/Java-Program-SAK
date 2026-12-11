# 📘 Java Silver 対策講座 / 6-16. import文 勉強ノート

> [📄 完全テキスト](../../text/java-silver/06-16-import-statement.md) ｜ [📝 確認問題](../../quiz/java-silver-quiz.md) ｜ [第6回まとめ](../by-lesson/lesson-06.md)

## ✅ 学習成果チェックリスト（シラバス）

- [ ] コンストラクタ、インスタンス化の説明ができること。
- [ ] パッケージとアクセス修飾子の関係を説明できること。
- [ ] ガベージコレクションについて説明できること。
- [ ] 必要なクラスをimportできること。

## 📌 単元要約

別パッケージに属するクラスを利用するための `import` 文の構文とルール、および `import` を使わずにクラスを指定する「完全修飾名」を学ぶ単元。`package` 文と併用する際の記述順序（`package` が先）や、利用される側のクラス・メソッドに `public` 修飾子が必要であることを確認する。

## 📝 要点サマリー

- `import パッケージ名.クラス名;`（または `import パッケージ名.*;`）で別パッケージのクラスを利用できる
- `package` 文と `import` 文を併用する場合は、必ず `package` 文を先に記述する
- 別パッケージから利用される側のクラスやメソッドは `public` でないと参照できない
- `jp.ssie.Pack` のようにパッケージ名からクラス名までを全て書く「完全修飾名」を使えば `import` 文なしで利用でき、同名クラスの衝突も防げる

## 💻 重要コマンド・コード例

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

## 📖 重要用語の解説

| 用語 | 意味・解説 |
|---|---|
| import文 | 異なるパッケージ内のクラスを利用するために記述する文。`*` でパッケージ内の全クラスを指定可能。 |
| 完全修飾名 | `jp.ssie.Pack` のようにパッケージ名からクラス名まで全て記述する名称。同名クラスの衝突回避に有効。 |

## ✍️ 自分のメモ

> ここに分からなかった点・覚えたいことを書く
