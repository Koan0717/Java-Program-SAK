# Java Silver 対策講座 / 4. Javaアルゴリズム

- **教科書**: Java Silver 対策講座
- **シラバス区分**: JavaSilver対策講座
- **対応回次**: 第2回
- **ページ数**: 32 ページ
- **取得日時**: 2026-12-10T07:04:52.716Z
- **URL**: https://app.bookns.jp/
- **学習リンク**: [📘 単元勉強ノート](../../notes/java-silver/04-java-algorithm.md) ｜ [📝 確認問題](../../quiz/java-silver-quiz.md)

## 📌 単元の概要

Javaにおけるプログラムのフロー制御（条件分岐と繰り返し）を網羅的に学びます。短絡評価を行う論理演算子（&&と&の違い）、if / else if / 条件演算子 / switch文による分岐、for / while / do-whileとネストによる反復処理、さらにbreak・continue・ラベルを使った高度なループ制御を習得します。

## 📑 節一覧

1. **4-1. ポイント**（p.1 / 1枚）
2. **4-2. 論理演算子**（p.2〜4 / 3枚）
3. **4-3. フロー制御と条件分岐**（p.5 / 1枚）
4. **4-4. if文**（p.6〜8 / 3枚）
5. **4-5. else if文**（p.9〜10 / 2枚）
6. **4-6. 条件演算子**（p.11 / 1枚）
7. **4-7. switch文**（p.12〜15 / 4枚）
8. **4-8. for文**（p.16〜17 / 2枚）
9. **4-9. while文**（p.18〜20 / 3枚）
10. **4-10. do-while文**（p.21〜22 / 2枚）
11. **4-11. ネストする繰り返し**（p.23〜24 / 2枚）
12. **4-12. break文とcontinue文**（p.25〜28 / 4枚）
13. **4-13. ラベル**（p.29〜31 / 3枚）
14. **4-14. まとめ**（p.32 / 1枚）

---

## 4-1. ポイント

### ページ 1：第3章 Javaアルゴリズム - この章のポイント

第3章ではアルゴリズムを学んでいきます。
ポイント!!
・論理演算子
・条件分岐
  - if文
  - else-if文
  - switch文
・繰り返し文
  - for文
  - while文、do-while文

## 4-2. 論理演算子

### ページ 2：第3章 Javaアルゴリズム - 論理演算子（Sample3_1.java）

サンプルプログラムで見てみましょう。
論理演算子の使用例（Sample3_1.java）。
[&]の場合は左辺がfalseでも右辺が評価されるため a=6, b=6 となる。[&&]の場合は短絡評価（ショートサーキット）により左辺がfalseの時点で右辺が評価されないため a=7, b=6 のままとなる。
実行結果：
[&]の場合
b1 = false, a = 6, b = 6
[&&]の場合
b1 = false, a = 7, b = 6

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

### ページ 3：第3章 Javaアルゴリズム - 論理演算子（Sample3_1.java）

論理演算子「&」と「&&」の挙動比較サンプル（Sample3_1.java）。
「&」は左辺がfalseでも右辺を評価してb++が実行されるが、「&&」は左辺がfalseなら右辺を評価せずb++が実行されない。
実行結果：
[&]の場合: b1 = false, a = 6, b = 6
[&&]の場合: b1 = false, a = 7, b = 6

```
boolean b1 = a++ < 5 & b++ < 5;
b1 = a++ < 5 && b++ < 5;
```

### ページ 4：第3章 Javaアルゴリズム - 論理演算子（Sample3_1.java）

論理演算子「&」と「&&」の実行結果確認（Sample3_1.java）。
[&]の場合：b1 = false, a = 6, b = 6
[&&]の場合：b1 = false, a = 7, b = 6

## 4-3. フロー制御と条件分岐

### ページ 5：第3章 Javaアルゴリズム - フロー制御・条件分岐

■フロー制御
Java言語ではプログラムを実行すると、上から順番に一行ずつ実行されていきます。ですが、制御文を使用することで、処理の流れを変更したり複数回繰り返しループさせたりというようなフロー制御を行うことができます。
フロー制御とは、データの流れの調整・制御のことをいいます。主に繰り返しと条件分岐の2つがあります。

[図解] 条件分岐と繰り返しのフローチャート。
・条件分岐：開始 → iに5を代入 → 「iは10以上ですか？」→ はいなら「10以上です。」、いいえなら「10未満です。」→ 終了。
・繰り返し：開始 → iに0を代入 → （iに1を足す → 処理を行う → iが10ならば終了）を繰り返す → 終了。

■条件分岐
条件分岐とは、『もし〜ならば、この処理をして、もし〜ではないなら、こんな処理をして』と、条件によって処理内容を変更する構文です。
Java言語では、条件分岐の処理をする文として、if文とswitch文があります。

## 4-4. if文

### ページ 6：第3章 Javaアルゴリズム - if文の基本構文

■if文
if文は、指定した条件の結果に応じて、処理内容を変えて実行する場合に使用します。
if文は、条件式がtrueの場合は処理1を実行し、falseの場合は処理2を実行します。
また、falseのとき処理を何も行わない場合は、else以下を省略することができます。
結果の判定は、boolean値（true または false）で行うため条件式は、boolean値（true または false）になる式でなければなりません。

[図解] if-else文のフローチャート：開始 → 条件式判定 → trueなら処理1、falseなら処理2 → 終了。

```
if (条件式) {
    処理1; // (true の場合)
} else {
    処理2; // (false の場合)
}
```

### ページ 7：第3章 Javaアルゴリズム - if文の波括弧 {} 省略

○if文
処理が1つの場合は、{} を省略できます。
処理1は条件式がtrueの場合に実行されますが、処理2は条件式の結果に関係なく実行されます。
[図解] {} を省略した場合のフローチャート：条件式がtrueなら処理1を実行し、falseなら処理1をスキップするが、いずれの場合も処理2は必ず実行される。

```
if (条件式)
    処理1;
    処理2;
```

### ページ 8：第3章 Javaアルゴリズム - if文の使用例（Sample3_2.java）

if文の使用例（Sample3_2.java）。
実行結果：xの値は100です。
上記の実行結果と同じになったら、「x」の値を変更して実行してみましょう。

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

## 4-5. else if文

### ページ 9：第3章 Javaアルゴリズム - else if文の使用例（Sample3_3.java）

else-if文の使用例（Sample3_3.java）。
複数の条件を順に判定し、最初にtrueとなったブロックのみを実行する。x = 85 のため実行結果は「合格です。」となる。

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

### ページ 10：第3章 Javaアルゴリズム - else if文の実行結果確認（Sample3_3.java）

else-if文のサンプル（Sample3_3.java）と実行結果：「合格です。」。

## 4-6. 条件演算子

### ページ 11：第3章 Javaアルゴリズム - 条件演算子（三項演算子）

■条件演算子
if文のように2つの項目を比較するもの以外に、3つの項目を比べる演算子があります。それを、条件演算子といいます。または、三項演算子といいます。
構文：条件式 ? 式1 : 式2
条件式がtrueならば式1を行い、falseならば式2を行います。このように、「条件式」「式1」「式2」の3つの項目から導き出します。

Sample3_4.javaの実行結果：
18歳以上ですか？
18歳未満です

```
条件式 ? 式1 : 式2
```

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

## 4-7. switch文

### ページ 12：第3章 Javaアルゴリズム - switch文の使用例（Sample3_5.java）

switch文の使用例（Sample3_5.java）。
変数 i の値に応じて一致する case を実行し、break で抜ける。いずれにも一致しない場合は default が実行される。
実行結果：i は 2 です。
※変数『i』の数字を変えてみたりしてみましょう。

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

### ページ 13：第3章 Javaアルゴリズム - switch文（Sample3_5.java 確認）

switch文のサンプルプログラム（Sample3_5.java）。int i = 2; のとき case 2 が一致し「i は 2 です。」と出力される。

### ページ 14：第3章 Javaアルゴリズム - switch文（Sample3_5.java 確認）

switch文のサンプルプログラム（Sample3_5.java）。各 case の末尾に break; を記述して switch ブロックを抜ける。

### ページ 15：第3章 Javaアルゴリズム - switch文（Sample3_5.java 確認）

switch文のサンプルプログラム（Sample3_5.java）の実行結果：「i は 2 です。」。

## 4-8. for文

### ページ 16：第3章 Javaアルゴリズム - for文の使用例（Sample3_6.java）

for文の使用例（Sample3_6.java）。
カウンタ変数の初期化は for 文の中で行うことも、ループ外で行って初期化式を省略することも可能。
実行結果：
12345678910
12345678910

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

### ページ 17：第3章 Javaアルゴリズム - for文（Sample3_6.java 確認）

for文のサンプル（Sample3_6.java）。初期化式をループ外に記述して for (; y <= 10; y++) と省略しても同様に 12345678910 が出力される。

## 4-9. while文

### ページ 18：第3章 Javaアルゴリズム - while文の基本構文

■while文
while文は、指定された条件が真である間は、繰り返し処理を実行します。
まず最初に条件式を判別します。式はboolean型（true、false）を返すものでないといけません。式の値がtrueの場合、繰り返し処理を実行します。繰り返し処理を実行した後、再び条件式の判別を行い、値がtrueである限り繰り返します。
条件式にtrueといれた場合は、常に真のため無限ループします。
また、falseといれた場合は、繰り返し処理に移れないので、コンパイルエラーとなります。

[図解] while文のフローチャート：開始 → 条件式判定 → trueなら繰り返す処理を実行し条件式へ戻る、falseなら終了。

```
while (条件式) {
    繰り返す処理;
}
```

### ページ 19：第3章 Javaアルゴリズム - while文の使用例（Sample3_7.java）

while文の使用例（Sample3_7.java）。1から10までの総和を求める。
実行結果：1から10までの総和は 55です。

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

### ページ 20：第3章 Javaアルゴリズム - while文のトレース図

Sample3_7.java（スライド表記：Sample3_6.java）の動作トレース解説。
[図解] sumとcntの推移表：1回目(sum=0, cnt=1, 1<=10 OK)、2回目(sum=1, cnt=2, OK)、3回目(sum=3, cnt=3, OK)・・・9回目(sum=45, cnt=9, OK)、10回目(sum=55, cnt=10, OK)、11回目(cnt=11, 11<=10 NGとなり繰り返しを止めるので足さない)。

## 4-10. do-while文

### ページ 21：第3章 Javaアルゴリズム - do-while文の基本構文

■do-while文
do-while文は、最低1回は繰り返し処理を実行したい場合に使用します。
まず最初に繰り返す処理の実行を行います。その後、条件式の判別を行います。式はboolean型（true、false）を返すものでないといけません。式が初めからfalseを返す場合でも必ず一度は繰り返し処理が実行されます。

while文とdo-while文の違い：
・while文：最初に条件判定を行ってから繰り返し処理に入ります。
・do-while文：最初に繰り返し処理を行い、その後条件判定を行います。

[図解] do-while文のフローチャート：開始 → 繰り返し処理 → 条件式判定 → trueなら繰り返し処理へ戻る、falseなら終了。

```
do {
    繰り返し処理;
} while (条件式);
```

### ページ 22：第3章 Javaアルゴリズム - do-while文の使用例（Sample3_8.java）

do-while文の使用例（Sample3_8.java）。
実行結果：0 から 10 までの整数が1行ずつ出力される。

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

## 4-11. ネストする繰り返し

### ページ 23：第3章 Javaアルゴリズム - ネストする繰り返し（Sample3_9.java）

■ネストする繰り返し
繰り返し文では、for文の中にfor文を使用するといったような、ネスト（入れ子）にすることが可能です。
ネストの使用例（Sample3_9.java）：二重forループで九九の表を出力する。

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

### ページ 24：第3章 Javaアルゴリズム - ネストする繰り返し（実行結果と解説）

○Sample3_9.javaの実行結果
1の段から9の段までの九九の表（9×9）が整列して出力される。

解説：
・3行目：i変数を0で初期化し0から9未満まで繰り返す外側のループ（行・縦）。
・4行目：j変数を0で初期化し0から9未満まで繰り返す内側のループ（列・横）。
・5行目：(i + 1) と (j + 1) を掛けた値を k に代入。
・6行目：k が 10 未満ならば true。
・7、9行目：1桁なら半角スペース2つ、2桁なら半角スペース1つを付けて整列させる。

## 4-12. break文とcontinue文

### ページ 25：第3章 Javaアルゴリズム - break文

■break文とcontinue文
for文、while文、do-while文の繰り返し文は、条件式が真である間はループし続けていましたが、場合によってはその処理の途中でループから抜けたい場面があります。そういった時は、break文とcontinue文を使用します。
break文は、繰り返しの途中でその繰り返しを強制的に抜けます。また、繰り返し文の無限ループから抜け出す場合にも使用します。

[図解] break文無しとbreak文有りの処理フロー比較：break文があると、後続の処理2と処理3は実行せず、繰り返し制御から抜け出して次の処理へ進む。

### ページ 26：第3章 Javaアルゴリズム - break文の使用例（Sample3_10.java）

break文の使用例（Sample3_10.java）。
for文では条件式を省略した場合、条件が常にtrueであると判断される為、無限ループとなります。
そのため3行目 for文の条件式が省略されているSample3_10.javaでは無限ループとなります。そして5行目 break文を記述し強制的にfor文を抜けるという処理になります。
実行結果：
i = 0
i = 1
i = 2
for文の後の処理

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

### ページ 27：第3章 Javaアルゴリズム - continue文

○continue文
continue文は、残りの処理ブロックはスキップしますがループ自体は抜けず、その繰り返し文の条件式に移動して、再び繰り返し処理の初めから実行します。
なお、繰り返し文内のみ有効となる為、ループの外側に記述をするとコンパイルエラーとなります。

[図解] continue文無しとcontinue文有りの処理フロー比較：continue文があると、処理2と処理3は行わず、次の繰り返し処理へ移る。

### ページ 28：第3章 Javaアルゴリズム - continue文の使用例（Sample3_11.java）

continue文の使用例（Sample3_11.java）。3の倍数をスキップして出力する。
実行結果：
i = 1
i = 2
i = 4
i = 5
i = 7
i = 8
for文の後の処理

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

## 4-13. ラベル

### ページ 29：第3章 Javaアルゴリズム - ラベルの基本構文

■ラベル
繰り返し文を抜け出すのに、break文やcontinue文を用いてきましたが、ネストされた繰り返し文では、一番近い繰り返し文からのみ抜け出すことができました。一回で一番外側のループブロックを抜けるためには、ラベルを使用します。
ラベルとは、for文やwhile文などのループブロックを抜け出す際に用いる方法の一つです。抜け出したい場所に任意に記載することができます。
抜け出す処理のところと、抜け出すループブロックのところにラベル名を記述します。
[図解] 内側ループから「break ラベル名;」を実行すると、外側ループの残りの処理も行わず、外側のループブロックを一気に抜ける。

```
ラベル名:
for (条件) {
    for (条件) {
        処理;
        break ラベル名;
    }
}
```

### ページ 30：第3章 Javaアルゴリズム - ラベルの使用例（Sample3_12.java）

ラベルの使用例（Sample3_12.java）。
・i * j > 20 なら break label1; で外側の i のループを終了。
・i == 1 なら break; で内側の j のループを抜けて i の次のループへ。
・j % 2 == 1 なら continue; で j の次のループへ。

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

### ページ 31：第3章 Javaアルゴリズム - ラベルの実行結果（Sample3_12.java）

○Sample3_12.javaの実行結果
4
8
12
16
6
12
18

## 4-14. まとめ

### ページ 32：第3章 Javaアルゴリズム - まとめ

まとめ
・論理演算子 - [ && ]、[ & ]、[ || ]、[ | ]
・フロー制御 - 繰り返し、条件分岐
・if文 - 条件がtrueの場合とfalseの場合でそれぞれ処理を行うプログラム。
・else-if文 - 複数の条件を設けたプログラム。
・switch文 - 多分岐条件。条件に合うパターンの処理を行うプログラム。
・for文 - 指定した回数分繰り返すプログラム。
・while文 - 指定した条件になるまで繰り返すプログラム。
・do-while文 - 指定した条件になるまで繰り返すプログラムだが、初めに1回処理を行う。
・ネスト - 繰り返し制御の中でさらに繰り返し制御を行うプログラム。「入れ子」ともいう。
・break文 - 繰り返し制御から抜けることができる。
・continue文 - 宣言以降の処理は行わず、繰り返しを行うプログラム。
・ラベル - 一番外側の繰り返し文を制御する際に使用する。

