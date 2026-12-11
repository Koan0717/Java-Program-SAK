# 📗 第2回：[Java Silver] Javaアルゴリズム まとめノート

> [📚 総合目次](../../README.md) ｜ [📝 第2回 確認問題](../../quiz/by-lesson/lesson-02-quiz.md)

## ✅ この回の学習成果チェックリスト

- [ ] 条件式を正しく記述できること
- [ ] 逐次実行、条件分岐、繰り返しを用いた基本的なアルゴリズムを理解する。

## 📘 Java Silver 対策講座 / 4. Javaアルゴリズム

> [📄 完全テキスト](../../text/java-silver/04-java-algorithm.md) ｜ [📘 単元別ノート](../java-silver/04-java-algorithm.md)

### 📌 単元要約

Javaにおけるプログラムのフロー制御（条件分岐と繰り返し）を網羅的に学びます。短絡評価を行う論理演算子（&&と&の違い）、if / else if / 条件演算子 / switch文による分岐、for / while / do-whileとネストによる反復処理、さらにbreak・continue・ラベルを使った高度なループ制御を習得します。

### 📝 要点サマリー

- 論理演算子「&&」は左辺がfalseのとき右辺を評価しない（短絡評価）が、「&」は左辺がfalseでも右辺を評価する。
- if文やwhile文の条件式は必ず boolean 型（true / false）になる式でなければならない。
- if文で波括弧 {} を省略した場合、条件の対象になるのは直後の1文のみ。
- 条件演算子（三項演算子）は「条件式 ? 式1 : 式2」の形式で記述する。
- while(false) のように繰り返し処理に一度も到達できない記述はJavaではコンパイルエラーとなる。
- do-while文は最初に1回処理を実行してから条件判定を行うため、最低1回の実行が保証される。
- for文で条件式を省略すると常にtrueとみなされ無限ループとなるため、break文で抜ける。
- continue文はループの外側に記述するとコンパイルエラーとなる。
- ネストされたループから外側のループを一気に抜けるには「ラベル名:」と「break ラベル名;」を使用する。

### 💻 重要コマンド・コード例

**ページ2（第3章 Javaアルゴリズム - 論理演算子（Sample3_1.java））**

```
public class Sample3_1 {
    public static void main(String args[]) {
        int a = 5;
        int b = 5;

        System.out.println("[&]の場合");
        boolean b1 = a++ < 5 & b++ < 5;
        System.out.println("b1 = " + b1 + ", a = " + a + ", b = " + b);

        System.out.println("[&&]の場合");
        b1 = a++ < 5 && b++ < 5;
        System.out.println("b1 = " + b1 + ", a = " + a + ", b = " + b);
    }
}
```

**ページ3（第3章 Javaアルゴリズム - 論理演算子（Sample3_1.java））**

```
boolean b1 = a++ < 5 & b++ < 5;
b1 = a++ < 5 && b++ < 5;
```

**ページ6（第3章 Javaアルゴリズム - if文の基本構文）**

```
if (条件式) {
    処理1; // (true の場合)
} else {
    処理2; // (false の場合)
}
```

**ページ7（第3章 Javaアルゴリズム - if文の波括弧 {} 省略）**

```
if (条件式)
    処理1;
    処理2;
```

**ページ8（第3章 Javaアルゴリズム - if文の使用例（Sample3_2.java））**

```
public class Sample3_2 {
    public static void main(String args[]) {
        int x = 100;
        if (x == 100) {
            System.out.println("xの値は100です。");
        } else {
            System.out.println("xの値は100以外です。");
        }
    }
}
```

**ページ9（第3章 Javaアルゴリズム - else if文の使用例（Sample3_3.java））**

```
public class Sample3_3 {
    public static void main(String args[]) {
        int x = 85;
        if (x == 100) {
            System.out.println("満点です！");
        } else if (x >= 80) {
            System.out.println("合格です。");
        } else if (x < 80 && x >= 60) {
            System.out.println("がんばりました。");
        } else {
            System.out.println("もっとがんばりましょう。");
        }
    }
}
```

**ページ11（第3章 Javaアルゴリズム - 条件演算子（三項演算子））**

```
条件式 ? 式1 : 式2
```

**ページ11（第3章 Javaアルゴリズム - 条件演算子（三項演算子））**

```
public class Sample3_4 {
    public static void main(String args[]) {
        int age = 15;

        System.out.println("18歳以上ですか？");
        String str = age < 18 ? "18歳未満です" : "18歳以上です。";
        System.out.println(str);
    }
}
```

**ページ12（第3章 Javaアルゴリズム - switch文の使用例（Sample3_5.java））**

```
public class Sample3_5 {
    public static void main(String args[]) {
        int i = 2;
        switch (i) {
        case 1:
            System.out.println("i は 1 です。");
            break;
        case 2:
            System.out.println("i は 2 です。");
            break;
        default:
            System.out.println("i は 1 でも 2 でもありません。");
        }
    }
}
```

**ページ16（第3章 Javaアルゴリズム - for文の使用例（Sample3_6.java））**

```
class Sample3_6 {
    public static void main(String args[]) {
        for (int x = 1; x <= 10; x++) {
            System.out.print(x);
        }

        System.out.println(); // 改行します。

        int y = 1; // 初期化はループ外でも可能
        for (; y <= 10; y++) {
            System.out.print(y);
        }
    }
}
```

**ページ18（第3章 Javaアルゴリズム - while文の基本構文）**

```
while (条件式) {
    繰り返す処理;
}
```

**ページ19（第3章 Javaアルゴリズム - while文の使用例（Sample3_7.java））**

```
public class Sample3_7 {
    public static void main(String[] args) {
        int cnt = 1;
        int sum = 0;
        while (cnt <= 10) {
            sum += cnt;
            cnt++;
        }
        System.out.println("1から10までの総和は " + sum + "です。");
    }
}
```

**ページ21（第3章 Javaアルゴリズム - do-while文の基本構文）**

```
do {
    繰り返し処理;
} while (条件式);
```

**ページ22（第3章 Javaアルゴリズム - do-while文の使用例（Sample3_8.java））**

```
public class Sample3_8 {
    public static void main(String[] args) {
        int a = 0;
        do {
            System.out.println(a);
            a++;
        } while (a <= 10);
    }
}
```

**ページ23（第3章 Javaアルゴリズム - ネストする繰り返し（Sample3_9.java））**

```
class Sample3_9 {
    public static void main(String args[]) {
        for (int i = 0; i < 9; i++) {
            for (int j = 0; j < 9; j++) {
                int k = (i + 1) * (j + 1);
                if (k < 10) {
                    System.out.print("  " + k);
                } else {
                    System.out.print(" " + k);
                }
            }
            System.out.println();
        }
    }
}
```

**ページ26（第3章 Javaアルゴリズム - break文の使用例（Sample3_10.java））**

```
class Sample3_10 {
    public static void main(String args[]) {
        for (int i = 0;; i++) {
            if (i == 3) {
                break;
            }
            System.out.println("i = " + i);
        }
        System.out.println("for文の後の処理");
    }
}
```

**ページ28（第3章 Javaアルゴリズム - continue文の使用例（Sample3_11.java））**

```
class Sample3_11 {
    public static void main(String args[]) {
        for (int i = 0; i < 10; i++) {
            if ((i % 3) == 0) {
                continue;
            }
            System.out.println("i = " + i);
        }
        System.out.println("for文の後の処理");
    }
}
```

**ページ29（第3章 Javaアルゴリズム - ラベルの基本構文）**

```
ラベル名:
for (条件) {
    for (条件) {
        処理;
        break ラベル名;
    }
}
```

**ページ30（第3章 Javaアルゴリズム - ラベルの使用例（Sample3_12.java））**

```
public class Sample3_12 {
    public static void main(String[] args) {
        label1: for (int i = 1; i < 10; i++) {
            for (int j = 1; j < 10; j++) {
                if (i * j > 20) {
                    break label1; // i のループを終了します。
                }
                if (i == 1) {
                    break; // j のループを抜けて、i の次のループが始まります。
                }
                if (j % 2 == 1) {
                    continue; // j の次のループが始まります。
                }
                System.out.println(i * j);
            }
        }
    }
}
```

### 📖 重要用語の解説

| 用語 | 意味・解説 |
|---|---|
| 論理演算子 (&&, &, \|\|, \|) | 真偽値の論理演算を行う演算子。&& と \|\| は短絡評価を行い、& と \| は常に両辺を評価する。 |
| フロー制御 | プログラムの処理の流れを条件分岐や繰り返しによって調整・制御すること。 |
| if / else if / else | boolean型の条件式に応じて処理を分岐する制御文。{} 省略時は直後の1文のみ対象。 |
| 条件演算子（三項演算子） | 「条件式 ? 式1 : 式2」の形式で、trueなら式1、falseなら式2を返す演算子。 |
| switch文 | 1つの値に応じて複数の case に分岐する多分岐構文。各 case の末尾に break を置く。 |
| for文 | 初期化・条件式・継続処理を指定して繰り返す構文。条件式を省略すると無限ループになる。 |
| while文 | 最初に条件判定を行い、true の間処理を繰り返す前判定ループ。while(false) はコンパイルエラー。 |
| do-while文 | 最初に処理を1回実行してから末尾で条件判定を行う後判定ループ。 |
| ネスト（入れ子） | 繰り返し文の中にさらに繰り返し文を記述する構造（二重ループなど）。 |
| break文 | 繰り返し処理や switch 文から強制的に抜け出す制御文。 |
| continue文 | 現在の繰り返し回の残りの処理をスキップし、次の繰り返しへ移る制御文。ループ外ではコンパイルエラー。 |
| ラベル (label:) | ネストされたループの外側に任意の名前を付け、break ラベル名; などで外側のループを一気に抜ける機能。 |

### ✍️ 自分のメモ

> ここに分からなかった点・覚えたいことを書く
