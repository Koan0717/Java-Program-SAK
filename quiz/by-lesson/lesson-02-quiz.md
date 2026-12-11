# 📝 第2回：[Java Silver] Javaアルゴリズム 確認問題

> [📚 総合目次](../../README.md) ｜ [📗 第2回 まとめノート](../../notes/by-lesson/lesson-02.md)
- 収録単元: 1 単元 ／ 問題数: **5 問**
- 答えと解説は `<details>` をクリックすると開きます。

## 4. Javaアルゴリズム（第2回）

> 復習リンク: [📘 単元勉強ノート](../../notes/java-silver/04-java-algorithm.md) ｜ [📄 テキスト](../../text/java-silver/04-java-algorithm.md)

### 問1（通し #1）【選択】

int a = 5, b = 5; boolean b1 = a++ < 5 && b++ < 5; を実行した後の a と b の値はどれか。

- A. a = 6, b = 6
- B. a = 6, b = 5
- C. a = 5, b = 5
- D. a = 5, b = 6

<details><summary>答えと解説</summary>

**答え:** B. a = 6, b = 5

左辺 a++ < 5 は 5 < 5 で false となり a は 6 になりますが、&& は短絡評価のため右辺 b++ < 5 は評価されず b は 5 のままです。

</details>

### 問2（通し #2）【選択】

Javaの while 文に関する記述として正しいものはどれか。

- A. while (false) { ... } と書くと0回実行されて正常終了する
- B. while (false) { ... } と書くとコンパイルエラーになる
- C. while 文の条件式には int 型の 0 や 1 を指定できる
- D. while 文は最低1回は必ず実行される

<details><summary>答えと解説</summary>

**答え:** B. while (false) { ... } と書くとコンパイルエラーになる

while(false) はブロック内の処理に到達できないためJavaではコンパイルエラーになります。また条件式は boolean 型のみ指定可能です。

</details>

### 問3（通し #3）【穴埋め】

ネストされた二重ループの内側から、外側のループブロックを一気に抜けるには、外側のループに [ ____ ] を付けて break する。

<details><summary>答えと解説</summary>

**答え:** ラベル

label1: for (...) { for (...) { break label1; } } のようにラベルを使用します。

</details>

### 問4（通し #4）【選択】

continue 文をループ（for / while / do-while）の外側に記述した場合どうなるか。

- A. 無視されて次の文が実行される
- B. プログラムが即座に終了する
- C. コンパイルエラーになる
- D. 実行時例外が発生する

<details><summary>答えと解説</summary>

**答え:** C. コンパイルエラーになる

continue 文は繰り返し文の内部でのみ有効であり、ループの外側に記述するとコンパイルエラーになります。

</details>

### 問5（通し #5）【記述】

int age = 15; のとき、条件演算子（三項演算子）を使って 18未満なら "18歳未満です"、そうでなければ "18歳以上です。" を String str に代入する1文を記述せよ。

<details><summary>答えと解説</summary>

**答え:** String str = age < 18 ? "18歳未満です" : "18歳以上です。";

条件演算子は「条件式 ? true時の式 : false時の式」の形式で記述します。

</details>
