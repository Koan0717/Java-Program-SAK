# 📝 第8回：[Java Silver] 継承、ポリモフィズム2 確認問題

> [📚 総合目次](../../README.md) ｜ [📗 第8回 まとめノート](../../notes/by-lesson/lesson-08.md)
- 収録単元: 9 単元 ／ 問題数: **19 問**
- 答えと解説は `<details>` をクリックすると開きます。

## 7-9. インタフェース（第8回）

> 復習リンク: [📘 単元勉強ノート](../../notes/java-silver/07-09-interface.md) ｜ [📄 テキスト](../../text/java-silver/07-09-interface.md)

### 問1（通し #1）【選択】

インタフェース内で宣言した変数に暗黙的に付与される修飾子の組み合わせとして正しいものはどれか？

- A. public static final
- B. public abstract
- C. private static final
- D. protected final

<details><summary>答えと解説</summary>

**答え:** A. public static final

インタフェース内の変数は暗黙的に public static final となり定数として扱われるため、宣言時に初期化しないとコンパイルエラーになります。

</details>

### 問2（通し #2）【穴埋め】

クラスがインタフェースを実装する際は [ ____ ] キーワードを使用し、オーバーライドしたメソッドには必ず public 修飾子を付ける。

<details><summary>答えと解説</summary>

**答え:** implements

class MyClass implements InterfaceA, InterfaceB {} のように implements を使用します。

</details>

### 問3（通し #3）【選択】

Java SE 8以降のインタフェースにおけるデフォルトメソッド・staticメソッドの仕様として誤っているものはどれか？

- A. staticメソッドに protected 修飾子を指定できる
- B. デフォルトメソッドのアクセス修飾子は省略すると public が付与される
- C. Objectクラスの equals() や toString() はデフォルトメソッドとして定義できない
- D. インタフェース同士は extends を使って複数継承できる

<details><summary>答えと解説</summary>

**答え:** A. staticメソッドに protected 修飾子を指定できる

インタフェースのstaticメソッドに指定できるのは public と private のみで、protected を記述するとコンパイルエラーになります。

</details>

## 7-10. 型変換（第8回）

> 復習リンク: [📘 単元勉強ノート](../../notes/java-silver/07-10-type-conversion.md) ｜ [📄 テキスト](../../text/java-silver/07-10-type-conversion.md)

### 問1（通し #4）【選択】

基本データ型の「暗黙的な型変換」の方向として正しいものはどれか？

- A. 格納領域が狭い型から広い型へ（例: int → double）
- B. 格納領域が広い型から狭い型へ（例: double → int）
- C. boolean型からint型へ
- D. どの基本データ型同士でも自動で変換される

<details><summary>答えと解説</summary>

**答え:** A. 格納領域が狭い型から広い型へ（例: int → double）

暗黙的な型変換はデータが失われない広い型（byte → short/char → int → long → float → double）の方向へ自動で行われます。

</details>

### 問2（通し #5）【穴埋め】

オブジェクト参照型の型変換が行えるのは、[ ____ ] 関係または実装関係にある型同士のみである。

<details><summary>答えと解説</summary>

**答え:** 継承

無関係なクラス同士ではオブジェクト参照型の型変換は行えません。

</details>

## 7-11. 基本データ型の型変換（第8回）

> 復習リンク: [📘 単元勉強ノート](../../notes/java-silver/07-11-primitive-type-conversion.md) ｜ [📄 テキスト](../../text/java-silver/07-11-primitive-type-conversion.md)

### 問1（通し #6）【選択】

次のうち、暗黙的な型変換が可能（コンパイルエラーにならない）なものはどれか？

- A. char → int
- B. double → float
- C. boolean → int
- D. int → short

<details><summary>答えと解説</summary>

**答え:** A. char → int

charはint, long, float, doubleへ暗黙的に拡大変換できます。double→floatやint→shortは縮小方向のためキャストが必要で、booleanは変換できません。

</details>

### 問2（通し #7）【穴埋め】

double d = 2.5; を int型へ明示的にキャストして変数 n に代入すると、n の値は [ ____ ] になる。

<details><summary>答えと解説</summary>

**答え:** 2

doubleからintへのキャストでは小数点以下（0.5）が切り捨てられ、2になります。

</details>

## 7-12. オブジェクト参照型の型変換（第8回）

> 復習リンク: [📘 単元勉強ノート](../../notes/java-silver/07-12-reference-type-conversion.md) ｜ [📄 テキスト](../../text/java-silver/07-12-reference-type-conversion.md)

### 問1（通し #8）【選択】

スーパークラス型変数にサブクラスのインスタンスを代入した場合（School s1 = new Students();）の挙動として正しいものはどれか？

- A. オーバーライドされたメソッドを呼ぶとサブクラス側の処理が実行される
- B. サブクラスで独自に追加したメソッドもそのまま呼び出せる
- C. 暗黙的型変換はできず必ずキャストが必要になる
- D. 抽象クラス型の変数には代入できない

<details><summary>答えと解説</summary>

**答え:** A. オーバーライドされたメソッドを呼ぶとサブクラス側の処理が実行される

オーバーライドされたメソッドは実体（サブクラス）側が優先して呼ばれます。ただし、スーパークラスにない独自メソッドはそのままでは呼べません。

</details>

### 問2（通し #9）【穴埋め】

実装クラスのオブジェクトをインタフェース型の変数に代入する型変換は [ ____ ] 的な型変換として行われる。

<details><summary>答えと解説</summary>

**答え:** 暗黙

実装クラス→インタフェース、サブクラス→スーパークラスの方向は暗黙的な型変換が可能です。

</details>

## 7-13. オブジェクト参照型のキャスト（第8回）

> 復習リンク: [📘 単元勉強ノート](../../notes/java-silver/07-13-reference-type-casting.md) ｜ [📄 テキスト](../../text/java-silver/07-13-reference-type-casting.md)

### 問1（通し #10）【穴埋め】

Subject s1 = new BlueSchool(); の変数 s1 を BlueSchool 型にキャストして変数 bs1 に代入するには、BlueSchool bs1 = [ ____ ] s1; と記述する。

<details><summary>答えと解説</summary>

**答え:** (BlueSchool)

参照型のキャストは (変換したい型) 変換元の変数 の形式で記述します。

</details>

### 問2（通し #11）【選択】

インタフェース型変数 s1 から、実装クラス BlueSchool にのみ定義された独自メソッド ensoku() を呼び出したい場合に必要な操作はどれか？

- A. s1 を BlueSchool 型へ明示的にキャストする
- B. そのまま s1.ensoku() を呼び出す
- C. ensoku() に static を付ける
- D. s1 を Object 型へ変換する

<details><summary>答えと解説</summary>

**答え:** A. s1 を BlueSchool 型へ明示的にキャストする

インタフェースに定義されていない実装クラス独自メソッドは、そのままでは呼び出せないため実装クラス型へのキャストが必要です。

</details>

## 7-14. ラッパークラス（第8回）

> 復習リンク: [📘 単元勉強ノート](../../notes/java-silver/07-14-wrapper-classes.md) ｜ [📄 テキスト](../../text/java-silver/07-14-wrapper-classes.md)

### 問1（通し #12）【選択】

基本データ型の int と char に対応するラッパークラスの組み合わせとして正しいものはどれか？

- A. Integer と Character
- B. Int と Char
- C. Integer と Char
- D. Int と Character

<details><summary>答えと解説</summary>

**答え:** A. Integer と Character

int は Integer、char は Character が対応するラッパークラスです。その他の6型は先頭を大文字にした名前（Byte, Short, Long, Float, Double, Boolean）です。

</details>

### 問2（通し #13）【穴埋め】

String型の文字列を double 型に変換するには、Double.[ ____ ](str) を呼び出す。

<details><summary>答えと解説</summary>

**答え:** parseDouble

ラッパークラス.parseXXX(String s) の構文に従い、double型への変換は Double.parseDouble() を使用します。

</details>

## 7-15. 文字列型のキャスト（第8回）

> 復習リンク: [📘 単元勉強ノート](../../notes/java-silver/07-15-string-type-casting.md) ｜ [📄 テキスト](../../text/java-silver/07-15-string-type-casting.md)

### 問1（通し #14）【選択】

String str1 = "10"; String str2 = "20"; のとき、System.out.println(str1 + str2); の出力結果はどれか？

- A. 1020
- B. 30
- C. コンパイルエラー
- D. 10 20

<details><summary>答えと解説</summary>

**答え:** A. 1020

String型同士の + 演算子は文字列連結として動作するため、"1020" が出力されます。30にしたい場合は Integer.parseInt() で int 型に変換します。

</details>

## 7-16. Java API（第8回）

> 復習リンク: [📘 単元勉強ノート](../../notes/java-silver/07-16-java-api.md) ｜ [📄 テキスト](../../text/java-silver/07-16-java-api.md)

### 問1（通し #15）【選択】

String obj1 = new String("こんにちは"); String obj2 = new String("こんにちは"); のとき、obj1 == obj2 と obj1.equals(obj2) の結果の組み合わせとして正しいものはどれか？

- A. obj1 == obj2 は false、obj1.equals(obj2) は true
- B. 両方とも true
- C. 両方とも false
- D. obj1 == obj2 は true、obj1.equals(obj2) は false

<details><summary>答えと解説</summary>

**答え:** A. obj1 == obj2 は false、obj1.equals(obj2) は true

new String() で別オブジェクトを生成しているため、参照先を比べる == は false、文字列内容を比べる equals() は true になります。

</details>

### 問2（通し #16）【穴埋め】

Math.[ ____ ]() メソッドは、0.0以上 1.0未満の double 型の乱数を返す。

<details><summary>答えと解説</summary>

**答え:** random

Math.random() は 0.0 <= 値 < 1.0 の範囲の double 値を返します。

</details>

### 問3（通し #17）【選択】

java.lang.Object クラスの説明として正しいものはどれか？

- A. すべてのクラスのルートであり、extends を書かなくても暗黙的に継承される
- B. extends Object と明示的に書かないと toString() は使えない
- C. Math クラスのようにインスタンス化できない
- D. 配列関連の arraycopy() メソッドを持つ

<details><summary>答えと解説</summary>

**答え:** A. すべてのクラスのルートであり、extends を書かなくても暗黙的に継承される

独自に定義したクラスはすべて暗黙的に Object クラスを継承するため、equals() や toString() などのメソッドを利用できます。

</details>

## 7-17. まとめ（第8回）

> 復習リンク: [📘 単元勉強ノート](../../notes/java-silver/07-17-summary.md) ｜ [📄 テキスト](../../text/java-silver/07-17-summary.md)

### 問1（通し #18）【選択】

「スーパークラスのインスタンスメソッドをサブクラスで再定義すること」を指す用語はどれか？

- A. オーバーライド
- B. オーバーロード
- C. キャスト
- D. インスタンス化

<details><summary>答えと解説</summary>

**答え:** A. オーバーライド

継承先（サブクラス）での再定義がオーバーライド、同一クラス内での引数違いの多重定義がオーバーロードです。

</details>

### 問2（通し #19）【穴埋め】

実行中のオブジェクト自身を表す参照変数は [ ____ ] であり、サブクラスからスーパークラスへアクセスするキーワードは super である。

<details><summary>答えと解説</summary>

**答え:** this

this は自オブジェクト、super はスーパークラスを参照するために使います。

</details>
