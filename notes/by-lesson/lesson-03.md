# 📗 第3回：[Java Silver] 配列 まとめノート

> [📚 総合目次](../../README.md) ｜ [📝 第3回 確認問題](../../quiz/by-lesson/lesson-03-quiz.md)

## ✅ この回の学習成果チェックリスト

- [ ] 固定長配列の定義、および初期代入ができること。
- [ ] 可変長配列を定義、要素の追加、取得ができること。
- [ ] 配列の全ての要素を出力するfor文が記述できること。

## 📘 Java Silver 対策講座 / 5. 配列

> [📄 完全テキスト](../../text/java-silver/05-arrays.md) ｜ [📘 単元別ノート](../java-silver/05-arrays.md)

### 📌 単元要約

Javaの固定長配列（1次元配列・多次元配列）の宣言・生成・初期化・デフォルト初期値・lengthプロパティと、可変長配列であるArrayList（add/get/remove/size）、ジェネリックスとラッパークラス、ダイヤモンド演算子、拡張for文、およびコマンドライン引数（String[] args）の使い方を学びます。

### 📝 要点サマリー

- 配列は同じ型のデータを複数持つ固定長の入れ物であり、生成後にサイズ変更できない。
- 配列のデフォルト初期値は、整数0、小数0.0、char '\u0000'、boolean false、参照型 null。
- 配列の範囲外インデックスへのアクセスは実行時エラー、異なる型の代入はコンパイルエラーになる。
- 要素数の取得は配列が「.length」、ArrayListが「.size()」メソッドである。
- ArrayListは java.util.ArrayList のimportが必要で、初期サイズ省略時は容量10から自動で拡張される。
- ジェネリックス <> には参照型のみ指定可能であり、int などの基本データ型は Integer などのラッパークラスを使う。
- ジェネリックスを使うことで不正な型の格納をコンパイル時に検知でき、取り出し時のキャストも不要になる。
- Java SE 7以降のダイヤモンド演算子 <> により、右辺の型指定を省略できる（new ArrayList<>()）。
- 拡張for文「for (型 変数 : 配列名)」は全要素を順に処理でき、インデックスは使用しない。
- コマンドライン引数はスペース区切りで渡し、main(String[] args) にString型配列として格納される。

### 💻 重要コマンド・コード例

**ページ2（第4章 配列 - 配列の宣言と生成）**

```
データの型[] 配列名;
データの型 配列名[];
```

**ページ2（第4章 配列 - 配列の宣言と生成）**

```
配列名 = new データ型[要素数];
```

**ページ3（第4章 配列 - 配列の1行宣言生成と初期値）**

```
データの型[] 配列名 = new データ型[要素数];
```

**ページ4（第4章 配列 - 要素への代入・初期化・配列の長さ(.length)）**

```
配列名[インデックス] = 値;
```

**ページ4（第4章 配列 - 要素への代入・初期化・配列の長さ(.length)）**

```
データ型[] 配列名 = {初期値1, 初期値2, ..., 初期値n};
```

**ページ4（第4章 配列 - 要素への代入・初期化・配列の長さ(.length)）**

```
配列名.length;
```

**ページ4（第4章 配列 - 要素への代入・初期化・配列の長さ(.length)）**

```
for (int i = 0; i < array.length; i++)
```

**ページ5（第4章 配列 - 配列の使用例（Sample4_1.java 前半））**

```
public class Sample4_1 {
    public static void main(String[] args) {
        int[] iar = new int[5]; // 配列の宣言
        // int[] iar = new int[] 初期値を入力して下さい、とエラーが出ます。

        iar[0] = 12; // 配列の初期化
        iar[1] = 3; // 異なるデータ型の代入は、コンパイルエラーになります
        iar[2] = 28; // iar[2] = 2.25
        iar[3] = 427; // 確保した領域外への代入は、実行時エラーになります
        iar[4] = 33; // iar[5] = 15

        System.out.println("iar[0]の値は " + iar[0] + " です。");
        System.out.println("iar[1]の値は " + iar[1] + " です。");
        System.out.println("iar[2]の値は " + iar[2] + " です。");

        String[] sar = { "One", "Two", "Three" }; // 配列の宣言と初期化

        System.out.println("sar[0]の値は " + sar[0] + " です。");
        System.out.println("sar[1]の値は " + sar[1] + " です。");
        System.out.println("sar[2]の値は " + sar[2] + " です。");
```

**ページ6（第4章 配列 - 配列の使用例（Sample4_1.java 後半・実行結果））**

```
int len = sar.length; // 配列の要素数を取得
        System.out.println("配列sarの要素の数は " + len + " です。");
    }
}
```

**ページ7（第4章 配列 - 多次元配列の宣言と生成）**

```
データ型[][] 配列名;
```

**ページ7（第4章 配列 - 多次元配列の宣言と生成）**

```
配列名 = new データ型[行の要素数n][列の要素数m];
```

**ページ7（第4章 配列 - 多次元配列の宣言と生成）**

```
データ型[][] 配列名 = new データ型[行の要素数n][列の要素数m];
```

**ページ8（第4章 配列 - 2次元配列の初期化と要素数）**

```
データ型[][] 配列名 = {
    {値1, 値2, ...},
    {値3, 値4, ...}
};
```

**ページ9（第4章 配列 - 多次元配列の使用例（Sample4_2.java））**

```
public class Sample4_2 {
    public static void main(String[] args) {
        int[][] array = new int[2][3]; // 配列の宣言

        array[0][0] = 1; // 配列の初期化
        array[0][2] = 3;
        array[1][0] = 4;
        array[1][1] = 5;
        array[1][2] = 6;

        for (int i = 0; i < array.length; i++) {
            for (int j = 0; j < array[i].length; j++) {
                System.out.println("array[" + i + "][" + j + "] = " + array[i][j]);
            }
        }
    }
}
```

**ページ11（第4章 配列 - ArrayListクラス（可変長配列））**

```
ArrayList<データ型> 変数名 = new ArrayList<データ型>(初期サイズ);
```

**ページ11（第4章 配列 - ArrayListクラス（可変長配列））**

```
ArrayList<String> strArray = new ArrayList<String>(3);
```

**ページ12（第4章 配列 - ArrayListのimport宣言と主なメソッド）**

```
import java.util.ArrayList;
```

**ページ12（第4章 配列 - ArrayListのimport宣言と主なメソッド）**

```
import java.util.*;
```

**ページ13（第4章 配列 - add()メソッドとget()メソッド）**

```
変数名.add(格納したいデータ);
```

**ページ13（第4章 配列 - add()メソッドとget()メソッド）**

```
変数名.get(インデックス);
```

**ページ14（第4章 配列 - ArrayListの使用例（Sample4_3.java））**

```
import java.util.ArrayList; // インポート宣言

public class Sample4_3 {
    public static void main(String[] args) {
        ArrayList<String> array = new ArrayList<String>(3); // 配列の宣言

        array.add("田中"); // 値の追加
        array.add("鈴木");
        array.add("高橋");

        System.out.println(array.get(1)); // 値の取り出し
    }
}
```

**ページ15（第4章 配列 - 初期サイズ省略とsize()メソッド（Sample4_4.java））**

```
import java.util.ArrayList;

public class Sample4_4 {
    public static void main(String[] args) {
        ArrayList<Integer> num = new ArrayList<Integer>(); // 初期値なし

        num.add(10);
        num.add(20);
        num.add(30);
        num.add(40);
        num.add(50);

        for (int i = 0; i < num.size(); i++) { // ArrayListは.lengthではなく.size()
            System.out.println(num.get(i));
        }
    }
}
```

**ページ17（第4章 配列 - ArrayListの要素削除（remove））**

```
配列名.remove(2);
```

**ページ18（第4章 配列 - ジェネリックスとラッパークラス）**

```
ArrayList<データ型> 変数名;
```

**ページ19（第4章 配列 - ジェネリックスの注意点）**

```
ArrayList<String> array = new ArrayList<String>(); // ○
ArrayList<String> array = new ArrayList<Integer>(); // ×
```

**ページ19（第4章 配列 - ジェネリックスの注意点）**

```
ArrayList<Integer> array = new ArrayList<Integer>();
array.add(10);   // 格納できる
array.add("10"); // "10"は文字列であるため格納できない
```

**ページ21（第4章 配列 - ジェネリックス有無のコード比較）**

```
// ジェネリックスを使用しない場合
ArrayList array = new ArrayList();
array.add(10);
array.add("佐藤");
```

**ページ21（第4章 配列 - ジェネリックス有無のコード比較）**

```
// ジェネリックスを使用する場合
ArrayList<Integer> array = new ArrayList<Integer>();
array.add(10);
array.add("佐藤"); // コンパイルエラー
```

**ページ22（第4章 配列 - ジェネリックスの使用例（Sample4_5.java 前半））**

```
import java.util.*;

public class Sample4_5 {
    public static void main(String[] args) {
        ArrayList<String> myList = new ArrayList<String>();
        String st1 = "ready";
        String st2 = "set";
        String st3 = "go";
        // Integer i = 123;
        myList.add(st1);
        myList.add(st2);
        myList.add(st3);
        // myList.add(i); // コンパイルエラー

        /* 拡張for文 */
        for (String st : myList) {
```

**ページ23（第4章 配列 - ジェネリックスの使用例（Sample4_5.java 後半・Iterator））**

```
System.out.println(st);
        }

        /* Iteratorを使用した取り出し
        String st = null;
        Iterator<String> itr = myList.iterator();
        while (itr.hasNext()) {
            st = itr.next();
            System.out.println(st);
        } */
    }
}
```

**ページ24（第4章 配列 - ジェネリックスの簡略化（ダイヤモンド演算子））**

```
// 従来
ArrayList<String> array = new ArrayList<String>();
// Java SE 7
ArrayList<String> array = new ArrayList<>();
```

**ページ25（第4章 配列 - 拡張for文）**

```
for (変数宣言 : 参照変数名) {
    繰り返し処理;
}
```

**ページ25（第4章 配列 - 拡張for文）**

```
String[] ar = {"a", "b", "c"};
for (String s : ar) {
    System.out.print(s + "-");
}
```

**ページ26（第4章 配列 - コマンドライン引数とは）**

```
public static void main(String[] args) {}
```

**ページ26（第4章 配列 - コマンドライン引数とは）**

```
java Sample4_6 佐藤 高橋 鈴木
```

**ページ27（第4章 配列 - コマンドライン引数の使用例（Sample4_6.java））**

```
public class Sample4_6 {
    public static void main(String[] args) {
        System.out.println(args[0]);
        System.out.println(args[1]);
        System.out.println(args[2]);
    }
}
```

### 📖 重要用語の解説

| 用語 | 意味・解説 |
|---|---|
| 配列 | 同じデータ型の値を複数格納できる固定長の入れ物。インデックスは0から始まる。 |
| length | 配列の要素数（長さ）を取得するフィールド（配列名.length）。 |
| 多次元配列 | 配列の中に配列を持つ構造（2次元配列は データ型[][] 配列名）。 |
| ArrayList | java.util.ArrayListクラス。要素の追加・削除が可能な可変長配列（リスト）。 |
| add() / get() / remove() / size() | ArrayListの主要メソッド。それぞれ要素の追加、取得、削除、要素数の取得を行う。 |
| ジェネリックス (<型>) | コレクション等に格納するデータ型を <> で指定する機能。型安全性をコンパイル時に保証する。 |
| ラッパークラス | 基本データ型を参照型として扱うためのクラス（int→Integer、char→Character 等）。 |
| ダイヤモンド演算子 (<>) | Java SE 7で導入された、右辺のジェネリックス型記述を省略して型推論させる記法。 |
| 拡張for文 | for (型 変数 : 配列/コレクション) の形式で全要素を順に処理するループ構文。 |
| コマンドライン引数 | プログラム実行時にスペース区切りで渡し、main(String[] args) の args 配列で受け取る値。 |

### ✍️ 自分のメモ

> ここに分からなかった点・覚えたいことを書く
