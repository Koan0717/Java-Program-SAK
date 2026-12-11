# 📝 第3回：[Java Silver] 配列 確認問題

> [📚 総合目次](../../README.md) ｜ [📗 第3回 まとめノート](../../notes/by-lesson/lesson-03.md)
- 収録単元: 1 単元 ／ 問題数: **5 問**
- 答えと解説は `<details>` をクリックすると開きます。

## 5. 配列（第3回）

> 復習リンク: [📘 単元勉強ノート](../../notes/java-silver/05-arrays.md) ｜ [📄 テキスト](../../text/java-silver/05-arrays.md)

### 問1（通し #1）【選択】

int[] iar = new int[5]; と生成した直後の iar[0] の初期値として正しいものはどれか。

- A. null
- B. 0
- C. 1
- D. コンパイルエラー

<details><summary>答えと解説</summary>

**答え:** B. 0

int型配列のデフォルト初期値は 0 です（参照型は null、boolean は false）。

</details>

### 問2（通し #2）【選択】

ArrayList に int 型の数値を格納したい場合、ジェネリックス <> に指定すべき型はどれか。

- A. int
- B. Int
- C. Integer
- D. Number[]

<details><summary>答えと解説</summary>

**答え:** C. Integer

ジェネリックスには参照型のみ指定できるため、int のラッパークラスである Integer を指定します。

</details>

### 問3（通し #3）【穴埋め】

通常の配列の要素数は「配列名.length」で取得するが、ArrayListの要素数は「リスト名.[ ____ ]」で取得する。

<details><summary>答えと解説</summary>

**答え:** size()

ArrayListの要素数を取得するメソッドは size() です。

</details>

### 問4（通し #4）【選択】

「java Sample4_6 佐藤 高橋 鈴木」と実行したとき、main(String[] args) 内の args[1] に格納される値はどれか。

- A. "Sample4_6"
- B. "佐藤"
- C. "高橋"
- D. "鈴木"

<details><summary>答えと解説</summary>

**答え:** C. "高橋"

クラス名の後にスペース区切りで渡した値が args[0] から順に格納されるため、args[0]="佐藤"、args[1]="高橋"、args[2]="鈴木" となります。

</details>

### 問5（通し #5）【記述】

String[] ar = {"a", "b", "c"}; の全要素を拡張for文で順に取り出し、System.out.println で出力するコードを記述せよ。

<details><summary>答えと解説</summary>

**答え:** for (String s : ar) { System.out.println(s); }

拡張for文は「for (要素の型 変数名 : 配列名)」の形式で記述します。

</details>
