# Java Silver 対策講座 確認問題

> [📚 総合目次](../README.md)
- 収録単元: 45 単元 ／ 問題数: **123 問**
- 答えと解説は `<details>` をクリックすると開きます。

## 2. オブジェクト指向（第1回）

> 復習リンク: [📘 単元勉強ノート](../notes/java-silver/02-object-oriented.md) ｜ [📄 テキスト](../text/java-silver/02-object-oriented.md)

### 問1（通し #1）【選択】

オブジェクトの属性（変数）と操作（メソッド）をひとまとめにし、外部から属性への直接アクセスを防いで情報隠蔽を実現する考え方を何というか。

- A. ポリモーフィズム
- B. カプセル化
- C. インスタンス化
- D. 汎化

<details><summary>答えと解説</summary>

**答え:** B. カプセル化

カプセル化により属性の値を変更できるのをメソッドからのみに限定し、情報隠蔽（データ隠蔽）によって安全性・再利用性・保守性を高めます。

</details>

### 問2（通し #2）【穴埋め】

実際の動作はオブジェクトごとに異なるが、外部からは同じインタフェースで扱えるようになる性質を [ ____ ]（多態性）という。

<details><summary>答えと解説</summary>

**答え:** ポリモーフィズム

犬は「わんわん」、猫は「ニャー」と動作は異なっても、同じ「鳴く」インタフェースで扱えるのがポリモーフィズムです。

</details>

### 問3（通し #3）【選択】

オブジェクト間の関係のうち、「全体-部分（Has a 関係）」が成り立ち、全体と部分がほぼ同時に生成・消滅する強い関係を何というか。

- A. 汎化
- B. 依存
- C. 実現
- D. コンポジション

<details><summary>答えと解説</summary>

**答え:** D. コンポジション

関連の中に集約（Has a 関係）があり、さらに全体と部分の結びつきが強く生成・消滅を共にする関係がコンポジションです。

</details>

### 問4（通し #4）【選択】

コンピュータの五大装置のうち、「CPU」が指す2つの装置の組み合わせはどれか。

- A. 入力装置と出力装置
- B. 主記憶装置と補助記憶装置
- C. 制御装置と演算装置
- D. 記憶装置と制御装置

<details><summary>答えと解説</summary>

**答え:** C. 制御装置と演算装置

コンピュータの五大装置は入力・記憶・制御・演算・出力装置であり、そのうちCPUは制御装置と演算装置を指します。

</details>

### 問5（通し #5）【記述】

「車は乗り物です（Car is a Vehicle.）」のように、共通部分を抽象化して上位クラスを導出する関係を何というか。また、このとき「乗り物」と「車」はそれぞれ何クラスと呼ばれるか。

<details><summary>答えと解説</summary>

**答え:** 関係は「汎化」。「乗り物」はスーパークラス、「車」はサブクラスと呼ばれる。

汎化（generalization）により抽象化されたクラスをスーパークラス、基になった具体的なクラスをサブクラスといいます。

</details>

## 3. Java基礎（第1回）

> 復習リンク: [📘 単元勉強ノート](../notes/java-silver/03-java-basics.md) ｜ [📄 テキスト](../text/java-silver/03-java-basics.md)

### 問1（通し #6）【選択】

コンパイル済みの `Sample2_1.class` をコマンドプロンプトから実行する正しいコマンドはどれか。

- A. javac Sample2_1.java
- B. javac Sample2_1.class
- C. java Sample2_1
- D. java Sample2_1.class

<details><summary>答えと解説</summary>

**答え:** C. java Sample2_1

コンパイルには `javac ソースファイル名.java`、実行には拡張子 `.class` を付けずに `java クラス名` を使います。

</details>

### 問2（通し #7）【選択】

数値リテラルにおけるアンダースコア「_」の使い方として、コンパイルエラーにならず正しいものはどれか。

- A. int c = _123;
- B. double d = 123_.456;
- C. int h = 0_7610;
- D. int i = 0x_12AF;

<details><summary>答えと解説</summary>

**答え:** C. int h = 0_7610;

先頭・末尾、小数点前後、0x/0bの前後途中には使えませんが、8進数を表す `0` の直後（`0_7610`）は使用可能です。

</details>

### 問3（通し #8）【穴埋め】

`int num = 10; System.out.println(num++);` を実行すると画面には [ ____ ] と表示され、その直後の `num` の値は 11 になる。

<details><summary>答えと解説</summary>

**答え:** 10

後置インクリメント `num++` は式を評価（10を出力）した後に1を足すため、出力は10になります。

</details>

### 問4（通し #9）【選択】

次のうち、Javaの識別子（変数名など）として使用できるものはどれか。

- A. 3test
- B. _
- C. var
- D. null

<details><summary>答えと解説</summary>

**答え:** C. var

数字先頭（3test）、Java 9以降の予約語（_単体）、nullリテラルは識別子に使えませんが、`var` は予約語ではないため識別子として使用可能です。

</details>

### 問5（通し #10）【選択】

`StringBuilder sb = new StringBuilder("ねつきたき"); sb.delete(3, 5);` を実行した後の `sb` の内容はどれか。

- A. ねつき
- B. ねつきた
- C. ねたき
- D. つきた

<details><summary>答えと解説</summary>

**答え:** A. ねつき

`delete(start, end)` は start位置（3番目「た」）から endの1つ前（4番目「き」）までを削除するため、「ねつき」になります。

</details>

### 問6（通し #11）【記述】

Javaの基本データ型（プリミティブ型）8種類をすべて挙げよ。

<details><summary>答えと解説</summary>

**答え:** byte, short, int, long, float, double, char, boolean

整数4種（byte/short/int/long）、実数2種（float/double）、文字（char）、論理値（boolean）の計8種類です。

</details>

## 4. Javaアルゴリズム（第2回）

> 復習リンク: [📘 単元勉強ノート](../notes/java-silver/04-java-algorithm.md) ｜ [📄 テキスト](../text/java-silver/04-java-algorithm.md)

### 問1（通し #12）【選択】

int a = 5, b = 5; boolean b1 = a++ < 5 && b++ < 5; を実行した後の a と b の値はどれか。

- A. a = 6, b = 6
- B. a = 6, b = 5
- C. a = 5, b = 5
- D. a = 5, b = 6

<details><summary>答えと解説</summary>

**答え:** B. a = 6, b = 5

左辺 a++ < 5 は 5 < 5 で false となり a は 6 になりますが、&& は短絡評価のため右辺 b++ < 5 は評価されず b は 5 のままです。

</details>

### 問2（通し #13）【選択】

Javaの while 文に関する記述として正しいものはどれか。

- A. while (false) { ... } と書くと0回実行されて正常終了する
- B. while (false) { ... } と書くとコンパイルエラーになる
- C. while 文の条件式には int 型の 0 や 1 を指定できる
- D. while 文は最低1回は必ず実行される

<details><summary>答えと解説</summary>

**答え:** B. while (false) { ... } と書くとコンパイルエラーになる

while(false) はブロック内の処理に到達できないためJavaではコンパイルエラーになります。また条件式は boolean 型のみ指定可能です。

</details>

### 問3（通し #14）【穴埋め】

ネストされた二重ループの内側から、外側のループブロックを一気に抜けるには、外側のループに [ ____ ] を付けて break する。

<details><summary>答えと解説</summary>

**答え:** ラベル

label1: for (...) { for (...) { break label1; } } のようにラベルを使用します。

</details>

### 問4（通し #15）【選択】

continue 文をループ（for / while / do-while）の外側に記述した場合どうなるか。

- A. 無視されて次の文が実行される
- B. プログラムが即座に終了する
- C. コンパイルエラーになる
- D. 実行時例外が発生する

<details><summary>答えと解説</summary>

**答え:** C. コンパイルエラーになる

continue 文は繰り返し文の内部でのみ有効であり、ループの外側に記述するとコンパイルエラーになります。

</details>

### 問5（通し #16）【記述】

int age = 15; のとき、条件演算子（三項演算子）を使って 18未満なら "18歳未満です"、そうでなければ "18歳以上です。" を String str に代入する1文を記述せよ。

<details><summary>答えと解説</summary>

**答え:** String str = age < 18 ? "18歳未満です" : "18歳以上です。";

条件演算子は「条件式 ? true時の式 : false時の式」の形式で記述します。

</details>

## 5. 配列（第3回）

> 復習リンク: [📘 単元勉強ノート](../notes/java-silver/05-arrays.md) ｜ [📄 テキスト](../text/java-silver/05-arrays.md)

### 問1（通し #17）【選択】

int[] iar = new int[5]; と生成した直後の iar[0] の初期値として正しいものはどれか。

- A. null
- B. 0
- C. 1
- D. コンパイルエラー

<details><summary>答えと解説</summary>

**答え:** B. 0

int型配列のデフォルト初期値は 0 です（参照型は null、boolean は false）。

</details>

### 問2（通し #18）【選択】

ArrayList に int 型の数値を格納したい場合、ジェネリックス <> に指定すべき型はどれか。

- A. int
- B. Int
- C. Integer
- D. Number[]

<details><summary>答えと解説</summary>

**答え:** C. Integer

ジェネリックスには参照型のみ指定できるため、int のラッパークラスである Integer を指定します。

</details>

### 問3（通し #19）【穴埋め】

通常の配列の要素数は「配列名.length」で取得するが、ArrayListの要素数は「リスト名.[ ____ ]」で取得する。

<details><summary>答えと解説</summary>

**答え:** size()

ArrayListの要素数を取得するメソッドは size() です。

</details>

### 問4（通し #20）【選択】

「java Sample4_6 佐藤 高橋 鈴木」と実行したとき、main(String[] args) 内の args[1] に格納される値はどれか。

- A. "Sample4_6"
- B. "佐藤"
- C. "高橋"
- D. "鈴木"

<details><summary>答えと解説</summary>

**答え:** C. "高橋"

クラス名の後にスペース区切りで渡した値が args[0] から順に格納されるため、args[0]="佐藤"、args[1]="高橋"、args[2]="鈴木" となります。

</details>

### 問5（通し #21）【記述】

String[] ar = {"a", "b", "c"}; の全要素を拡張for文で順に取り出し、System.out.println で出力するコードを記述せよ。

<details><summary>答えと解説</summary>

**答え:** for (String s : ar) { System.out.println(s); }

拡張for文は「for (要素の型 変数名 : 配列名)」の形式で記述します。

</details>

## 6-1. ポイント（第4回）

> 復習リンク: [📘 単元勉強ノート](../notes/java-silver/06-01-point.md) ｜ [📄 テキスト](../text/java-silver/06-01-point.md)

### 問1（通し #22）【選択】

クラス定義の章で学ぶ主要ポイントに含まれないものはどれか？

- A. SQLクエリの最適化
- B. コンストラクタ
- C. ガベージコレクション
- D. パッケージ文・インポート文

<details><summary>答えと解説</summary>

**答え:** A. SQLクエリの最適化

この章ではクラス、メソッド、インスタンス化、コンストラクタ、ガベージコレクション、アクセス制御、パッケージ文、インポート文を学びます。

</details>

### 問2（通し #23）【穴埋め】

クラス定義の章では、不要になったメモリを自動解放する仕組みである [ ____ ] や、クラスを整理するパッケージ文・インポート文なども学ぶ。

<details><summary>答えと解説</summary>

**答え:** ガベージコレクション

ガベージコレクション（およびそれを担うガベージコレクタ）はクラス定義の重要ポイントの一つです。

</details>

## 6-2. クラス作成（第4回）

> 復習リンク: [📘 単元勉強ノート](../notes/java-silver/06-02-class-creation.md) ｜ [📄 テキスト](../text/java-silver/06-02-class-creation.md)

### 問1（通し #24）【穴埋め】

クラス直下に定義された変数とメソッドを総称して [ ____ ] といい、それぞれメンバ変数、メンバメソッドと呼ぶ。

<details><summary>答えと解説</summary>

**答え:** メンバ

クラスの直下に定義される変数（属性）とメソッド（操作）をまとめて「メンバ」と呼びます。

</details>

### 問2（通し #25）【選択】

クラスを基にインスタンス化してオブジェクトを作成できるクラスを何と呼ぶか？

- A. 具象クラス
- B. 抽象クラス
- C. インタフェース
- D. ローカルクラス

<details><summary>答えと解説</summary>

**答え:** A. 具象クラス

インスタンス化してオブジェクトを生成できる通常のクラスを「具象クラス」と呼びます。

</details>

## 6-3. 変数宣言（第4回）

> 復習リンク: [📘 単元勉強ノート](../notes/java-silver/06-03-variable-declaration.md) ｜ [📄 テキスト](../text/java-silver/06-03-variable-declaration.md)

### 問1（通し #26）【選択】

明示的に初期化せずに使用した場合、コンパイルエラーになる変数はどれか？

- A. ローカル変数
- B. インスタンス変数
- C. static変数（クラス変数）
- D. すべてデフォルト値で初期化されるためエラーにならない

<details><summary>答えと解説</summary>

**答え:** A. ローカル変数

インスタンス変数とstatic変数はデフォルト値で自動初期化されますが、ローカル変数は自動初期化されないためコンパイルエラーになります。

</details>

### 問2（通し #27）【穴埋め】

クラス全体で1つだけ存在し、複数のオブジェクト間で値を共有する変数を [ ____ ]（またはクラス変数）と呼ぶ。

<details><summary>答えと解説</summary>

**答え:** static変数

static変数はクラスに紐づくため、インスタンスをいくつ生成しても1つだけ存在し共有されます。

</details>

### 問3（通し #28）【選択】

インスタンス変数のデフォルト値として正しい組み合わせはどれか？

- A. int: 0 / boolean: false / 参照型: null
- B. int: 0 / boolean: true / 参照型: ""
- C. int: null / boolean: false / 参照型: null
- D. int: 0 / boolean: 0 / 参照型: 0

<details><summary>答えと解説</summary>

**答え:** A. int: 0 / boolean: false / 参照型: null

整数型は0、floatは0.0f、doubleは0.0、charは\u0000、booleanはfalse、参照型はnullがデフォルト値です。

</details>

## 6-4. メソッド（第4回）

> 復習リンク: [📘 単元勉強ノート](../notes/java-silver/06-04-methods.md) ｜ [📄 テキスト](../text/java-silver/06-04-methods.md)

### 問1（通し #29）【選択】

Javaのメソッドの戻り値に関する説明として誤っているものはどれか？

- A. return文を使って複数の値を同時に返すことができる
- B. 戻り値を使用しない場合は戻り値の型に void を指定する
- C. 戻り値の型とreturn文で返す値の型が異なるとコンパイルエラーになる
- D. 基本データ型だけでなく参照型も戻り値として返すことができる

<details><summary>答えと解説</summary>

**答え:** A. return文を使って複数の値を同時に返すことができる

Javaのメソッドで返せる値は1つだけです（複数の値を返したい場合は配列やオブジェクトにまとめる必要があります）。

</details>

### 問2（通し #30）【穴埋め】

メソッドで戻り値を返さない場合、戻り値の型には [ ____ ] と記述する。

<details><summary>答えと解説</summary>

**答え:** void

戻り値が無いメソッドは `void` を指定します。

</details>

## 6-5. メソッドの呼び出し（第4回）

> 復習リンク: [📘 単元勉強ノート](../notes/java-silver/06-05-method-invocation.md) ｜ [📄 テキスト](../text/java-silver/06-05-method-invocation.md)

### 問1（通し #31）【選択】

クラス `MetTest` に `static void metTest1()` と `void metTest2()` が定義されているとき、コンパイルエラーになる呼び出しはどれか？（`MetTest mt = new MetTest();` とする）

- A. MetTest.metTest2();
- B. MetTest.metTest1();
- C. mt.metTest1();
- D. mt.metTest2();

<details><summary>答えと解説</summary>

**答え:** A. MetTest.metTest2();

metTest2() はインスタンスメソッドのため、クラス名から直接呼び出すことはできません。一方、staticメソッドはクラス名・参照変数のどちらからでも呼び出せます。

</details>

### 問2（通し #32）【選択】

staticメソッド内から同じクラス内の非staticメソッドを直接呼び出した場合、どうなるか？

- A. コンパイルエラーになる
- B. 正常に実行される
- C. 実行時例外が発生する
- D. 何もしない

<details><summary>答えと解説</summary>

**答え:** A. コンパイルエラーになる

staticメソッドはインスタンスが存在しなくても呼べるため、インスタンスに依存する非staticメソッドを直接呼び出すとコンパイルエラーになります。

</details>

## 6-6. インスタンス化（第6回）

> 復習リンク: [📘 単元勉強ノート](../notes/java-silver/06-06-instantiation.md) ｜ [📄 テキスト](../text/java-silver/06-06-instantiation.md)

### 問1（通し #33）【穴埋め】

`Car` クラスをインスタンス化して参照変数 `car1` に代入するには、`Car car1 = [ ____ ] Car();` と記述する。

<details><summary>答えと解説</summary>

**答え:** new

クラスのインスタンス化には `new` キーワードを使用します。

</details>

### 問2（通し #34）【選択】

1つのクラスからインスタンス化によって生成できるオブジェクトの数について正しいものはどれか？

- A. 1つのクラスから複数のオブジェクトをいくつでも生成できる
- B. 1つのクラスから生成できるオブジェクトは1つだけ
- C. static修飾子がないと複数生成できない
- D. 最大3つまで生成できる

<details><summary>答えと解説</summary>

**答え:** A. 1つのクラスから複数のオブジェクトをいくつでも生成できる

クラスは設計図であり、newキーワードを使って複数の独立したオブジェクト（car1, car2, car3など）を生成できます。

</details>

## 6-7. 変数のスコープ（第6回）

> 復習リンク: [📘 単元勉強ノート](../notes/java-silver/06-07-variable-scope.md) ｜ [📄 テキスト](../text/java-silver/06-07-variable-scope.md)

### 問1（通し #35）【選択】

`add()` メソッド内で宣言したローカル変数 `int y = 5;` を、同じクラス内の別メソッド `scopeSample()` から参照した場合どうなるか？

- A. スコープ外のためコンパイルエラーになる
- B. 5 が出力される
- C. デフォルト値の 0 が出力される
- D. 実行時に NullPointerException が発生する

<details><summary>答えと解説</summary>

**答え:** A. スコープ外のためコンパイルエラーになる

メソッド内で宣言されたローカル変数のスコープはそのメソッドブロック内のみのため、別メソッドからはアクセスできません。

</details>

### 問2（通し #36）【穴埋め】

変数を宣言した位置によって決まる、その変数にアクセスできる有効範囲のことを [ ____ ] という。

<details><summary>答えと解説</summary>

**答え:** スコープ

変数の有効範囲を「スコープ」と呼びます。

</details>

## 6-8. コンストラクタ（第6回）

> 復習リンク: [📘 単元勉強ノート](../notes/java-silver/06-08-constructors.md) ｜ [📄 テキスト](../text/java-silver/06-08-constructors.md)

### 問1（通し #37）【選択】

コンストラクタの定義ルールとして正しいものはどれか？

- A. クラス名と同じ名前にし、戻り値の型（void含む）は記述しない
- B. 戻り値の型には必ず void を記述する
- C. コンストラクタ名は任意の名前を付けられる
- D. 1つのクラスにコンストラクタは1つしか定義できない

<details><summary>答えと解説</summary>

**答え:** A. クラス名と同じ名前にし、戻り値の型（void含む）は記述しない

コンストラクタはクラス名と同名で、戻り値の型（voidも不可）を記述しません。またオーバーロードにより複数定義できます。

</details>

### 問2（通し #38）【穴埋め】

クラスをインスタンス化する際に必ず呼び出され、オブジェクトの初期化を行うブロックを [ ____ ] という。

<details><summary>答えと解説</summary>

**答え:** コンストラクタ

コンストラクタは `new` によるインスタンス化と同時に実行されます。

</details>

## 6-9. デフォルトコンストラクタ（第6回）

> 復習リンク: [📘 単元勉強ノート](../notes/java-silver/06-09-default-constructor.md) ｜ [📄 テキスト](../text/java-silver/06-09-default-constructor.md)

### 問1（通し #39）【選択】

クラス `Car2` に引数ありコンストラクタ `public Car2(String c, int n, double g)` のみを定義した場合、`new Car2()` を実行しようとするとどうなるか？

- A. コンパイルエラーになる
- B. デフォルトコンストラクタが自動で呼ばれる
- C. すべてのフィールドがnull/0で初期化される
- D. 実行時例外が発生する

<details><summary>答えと解説</summary>

**答え:** A. コンパイルエラーになる

コンストラクタを1つでも明示的に定義するとデフォルトコンストラクタは自動生成されないため、引数なしコンストラクタ呼び出しはコンパイルエラーになります。

</details>

### 問2（通し #40）【穴埋め】

クラスにコンストラクタが1つも記述されていない場合、コンパイル時に自動生成される引数・処理なしのコンストラクタを [ ____ ] という。

<details><summary>答えと解説</summary>

**答え:** デフォルトコンストラクタ

コンストラクタ未定義時にコンパイラが自動生成するのがデフォルトコンストラクタです。

</details>

## 6-10. staticイニシャライザ（第6回）

> 復習リンク: [📘 単元勉強ノート](../notes/java-silver/06-10-static-initializer.md) ｜ [📄 テキスト](../text/java-silver/06-10-static-initializer.md)

### 問1（通し #41）【選択】

staticイニシャライザを持つクラス `TestClass` を4回 `new TestClass(...)` した場合、staticイニシャライザは何回実行されるか？

- A. 1回だけ実行される
- B. 4回実行される
- C. 0回（明示的に呼ばないと実行されない）
- D. コンパイルエラーになる

<details><summary>答えと解説</summary>

**答え:** A. 1回だけ実行される

staticイニシャライザはクラスが初めて参照されたときに一度だけ実行されます。

</details>

### 問2（通し #42）【穴埋め】

クラスが初めて参照されたときに一度だけ実行される `static { ... }` ブロックを [ ____ ]（または静的初期化）という。

<details><summary>答えと解説</summary>

**答え:** staticイニシャライザ

staticイニシャライザはクラスのロード・初回参照時に1度だけ実行されます。

</details>

## 6-11. ガベージコレクション（第6回）

> 復習リンク: [📘 単元勉強ノート](../notes/java-silver/06-11-garbage-collection.md) ｜ [📄 テキスト](../text/java-silver/06-11-garbage-collection.md)

### 問1（通し #43）【選択】

ガベージコレクションに関する説明として正しいものはどれか？

- A. System.gc() を呼び出すとガベージコレクタの実行を促せるが、実行タイミングを完全に制御することはできない
- B. 参照変数に null を代入した瞬間に必ずメモリが解放される
- C. 基本データ型の変数もガベージコレクションの対象になる
- D. Runtime rt = new Runtime(); でRuntimeオブジェクトを生成して rt.gc() を呼ぶ

<details><summary>答えと解説</summary>

**答え:** A. System.gc() を呼び出すとガベージコレクタの実行を促せるが、実行タイミングを完全に制御することはできない

GCの実行はJVM任せであり、`System.gc()` や `Runtime.getRuntime().gc()` は実行を「促す」だけです。また `Runtime` は `new` できません。

</details>

### 問2（通し #44）【穴埋め】

JVMの空きメモリ容量を取得するには、`Runtime rt = Runtime.[ ____ ]();` でインスタンスを取得し、`rt.freeMemory()` を呼び出す。

<details><summary>答えと解説</summary>

**答え:** getRuntime

Runtimeクラスは `Runtime.getRuntime()` でインスタンスを取得します。

</details>

## 6-12. finalize()メソッド（第6回）

> 復習リンク: [📘 単元勉強ノート](../notes/java-silver/06-12-finalize-method.md) ｜ [📄 テキスト](../text/java-silver/06-12-finalize-method.md)

### 問1（通し #45）【選択】

finalize()メソッドに関する説明として正しいものはどれか？

- A. ガベージコレクタによるオブジェクト破棄寸前に呼び出されるが、厳密な実行タイミングは保証されない
- B. 任意のタイミングで確実に実行させることができるため、リソース解放はfinalize()のみに記述すべきである
- C. private void finalize() としてObjectクラスに定義されている
- D. Objectクラスには定義されていないため、インタフェースを実装する必要がある

<details><summary>答えと解説</summary>

**答え:** A. ガベージコレクタによるオブジェクト破棄寸前に呼び出されるが、厳密な実行タイミングは保証されない

finalize()はjava.lang.Objectに `protected void finalize()` として定義されており、実行タイミングは保証されないため、リソース解放は明示的に呼ぶ実装が推奨されます。

</details>

### 問2（通し #46）【穴埋め】

finalize()メソッドはすべてのクラスのスーパークラスである [ ____ ] クラスに定義されている。

<details><summary>答えと解説</summary>

**答え:** java.lang.Object

すべてのクラスはjava.lang.Objectを継承しており、Objectクラスにfinalize()メソッドが定義されています。

</details>

## 6-13. 基本データ型と参照型の違い（第6回）

> 復習リンク: [📘 単元勉強ノート](../notes/java-silver/06-13-primitive-vs-reference-types.md) ｜ [📄 テキスト](../text/java-silver/06-13-primitive-vs-reference-types.md)

### 問1（通し #47）【選択】

int型の変数 `num = 20` をメソッドに渡し、メソッド内で `num += 30` とした場合、呼び出し側の `num` の値はどうなるか？

- A. 20 のまま変わらない
- B. 50 に変更される
- C. コンパイルエラーになる
- D. 0 に初期化される

<details><summary>答えと解説</summary>

**答え:** A. 20 のまま変わらない

int型は基本データ型であり値のコピーが渡されるため、メソッド内での変更は呼び出し側に影響しません。

</details>

### 問2（通し #48）【選択】

`int[] array = {20, 40}` をメソッドに渡し、メソッド内で `array[0] += 30` とした場合、呼び出し側の `array[0]` の値はどうなるか？

- A. 20 のまま変わらない
- B. 50 に変更される
- C. 70 に変更される
- D. 実行時エラーになる

<details><summary>答えと解説</summary>

**答え:** B. 50 に変更される

配列はオブジェクト参照型でありオブジェクトへの参照が渡されるため、メソッド内での要素変更が呼び出し側にも反映されます。

</details>

### 問3（通し #49）【穴埋め】

メソッドの引数に基本データ型を渡すと値の [ ____ ] が渡され、オブジェクト参照型を渡すとオブジェクトへの参照が渡される。

<details><summary>答えと解説</summary>

**答え:** コピー

基本データ型は値のコピーが渡されるため、呼び出し側の変数は変更されません。

</details>

## 6-14. アクセス制御（第6回）

> 復習リンク: [📘 単元勉強ノート](../notes/java-silver/06-14-access-control.md) ｜ [📄 テキスト](../text/java-silver/06-14-access-control.md)

### 問1（通し #50）【選択】

別パッケージにあるサブクラスからアクセス可能なメンバのアクセス修飾子の組み合わせはどれか？

- A. public のみ
- B. public と protected
- C. public と protected と デフォルト
- D. すべてのアクセス修飾子

<details><summary>答えと解説</summary>

**答え:** B. public と protected

別パッケージのサブクラスからは public と protected にアクセスできます。デフォルト（指定なし）と private はアクセスできません。

</details>

### 問2（通し #51）【選択】

トップレベルのクラス宣言に指定できるアクセス修飾子はどれか？

- A. public と 指定なし（デフォルト）のみ
- B. public と private のみ
- C. public と protected のみ
- D. 4種類すべて

<details><summary>答えと解説</summary>

**答え:** A. public と 指定なし（デフォルト）のみ

表5-1の通り、クラスに指定できるのは public と指定なし（デフォルト）のみで、protected と private は不可です。

</details>

### 問3（通し #52）【穴埋め】

同一クラス内からのみアクセス可能とする、最も制限が強いアクセス修飾子は [ ____ ] である。

<details><summary>答えと解説</summary>

**答え:** private

private は同一クラス内のみアクセス可能で、他クラスから直接参照するとコンパイルエラーになります。

</details>

## 6-15. Javaパッケージ（第6回）

> 復習リンク: [📘 単元勉強ノート](../notes/java-silver/06-15-java-packages.md) ｜ [📄 テキスト](../text/java-silver/06-15-java-packages.md)

### 問1（通し #53）【選択】

`package` 文の記述位置に関するルールとして正しいものはどれか？

- A. ソースファイルの先頭に記述し、その前に書けるのは空白行とコメントのみ
- B. import文の後ろに記述する
- C. クラス宣言の中であればどこでもよい
- D. 1つのソースファイルに複数記述できる

<details><summary>答えと解説</summary>

**答え:** A. ソースファイルの先頭に記述し、その前に書けるのは空白行とコメントのみ

package文は必ずソースファイルの先頭に記述します。空白行とコメントのみpackage文の前に記入できます。

</details>

### 問2（通し #54）【選択】

`package jp.ssie;` に属する `Sample5_13` クラスを、パッケージ階層の最上層が見える `C:\ocjp` から実行する正しいコマンドはどれか？

- A. java Sample5_13
- B. java jp\ssie\Sample5_13
- C. java jp.ssie.Sample5_13
- D. java jp.ssie.Sample5_13.class

<details><summary>答えと解説</summary>

**答え:** C. java jp.ssie.Sample5_13

実行時はパッケージ名とクラス名をピリオド（`.`）で区切って指定します（コンパイル時はパス区切り `\`）。

</details>

### 問3（通し #55）【穴埋め】

ソースファイルに `package` 文を記述しなかった場合、そのクラスは [ ____ ] に属する扱いとなる。

<details><summary>答えと解説</summary>

**答え:** 無名パッケージ

パッケージ化しないクラスは無名パッケージ（デフォルトパッケージ）に属します。

</details>

## 6-16. import文（第6回）

> 復習リンク: [📘 単元勉強ノート](../notes/java-silver/06-16-import-statement.md) ｜ [📄 テキスト](../text/java-silver/06-16-import-statement.md)

### 問1（通し #56）【選択】

`package` 文と `import` 文を同じソースファイルに記述する場合の正しい順序とルールはどれか？

- A. package文を先に書き、その後にimport文を書く
- B. import文を先に書き、その後にpackage文を書く
- C. どちらが先でもコンパイルできる
- D. import文は1ファイルに1つしか書けない

<details><summary>答えと解説</summary>

**答え:** A. package文を先に書き、その後にimport文を書く

package文は必ずソースファイルの先頭に記述し、import文はその後に複数記述できます。

</details>

### 問2（通し #57）【穴埋め】

`import` 文を使わずに `jp.ssie.Pack` のようにパッケージ名からクラス名まで全て記述する名称を [ ____ ] という。

<details><summary>答えと解説</summary>

**答え:** 完全修飾名

完全修飾名を使うとimport文なしで他パッケージのクラスを利用でき、同名クラスの衝突も防げます。

</details>

## 6-17. Javaの主なパッケージ（第6回）

> 復習リンク: [📘 単元勉強ノート](../notes/java-silver/06-17-major-java-packages.md) ｜ [📄 テキスト](../text/java-silver/06-17-major-java-packages.md)

### 問1（通し #58）【穴埋め】

`String` や `Math` などの基本クラスを含む [ ____ ] パッケージは、`import` 文がなくても使用できる。

<details><summary>答えと解説</summary>

**答え:** java.lang

java.lang は基本パッケージのため、import文を省略してそのまま利用できます。

</details>

### 問2（通し #59）【選択】

`ArrayList` や `HashSet` などのコレクションクラスが含まれるパッケージはどれか？

- A. java.lang
- B. java.io
- C. java.util
- D. java.net

<details><summary>答えと解説</summary>

**答え:** C. java.util

ArrayList, HashSet, Vector などのコレクションフレームワークは java.util パッケージに含まれます。

</details>

## 6-18. -dオプション（第6回）

> 復習リンク: [📘 単元勉強ノート](../notes/java-silver/06-18-d-option.md) ｜ [📄 テキスト](../text/java-silver/06-18-d-option.md)

### 問1（通し #60）【穴埋め】

`package jp.ssie;` を宣言した `Sample5_16.java` をカレントディレクトリ配下にパッケージ階層ごと自動生成してコンパイルするコマンドは `javac [ ____ ] . Sample5_16.java` である。

<details><summary>答えと解説</summary>

**答え:** -d

`javac -d . Sample5_16.java` を実行すると、カレントディレクトリ配下に `jp\ssie\Sample5_16.class` が自動生成されます。

</details>

### 問2（通し #61）【選択】

`javac -d` オプションの生成場所指定について正しいものはどれか？

- A. 相対パスと絶対パスのどちらでも指定でき、パッケージに応じたディレクトリも自動作成される
- B. 絶対パスしか指定できない
- C. 事前にパッケージのディレクトリを手動作成しておかないとエラーになる
- D. 実行コマンド `java` のオプションである

<details><summary>答えと解説</summary>

**答え:** A. 相対パスと絶対パスのどちらでも指定でき、パッケージに応じたディレクトリも自動作成される

`-d` は `javac` のオプションで、相対パス・絶対パスどちらも指定でき、パッケージ階層ディレクトリも自動作成されます。

</details>

## 6-19. まとめ（第6回）

> 復習リンク: [📘 単元勉強ノート](../notes/java-silver/06-19-summary.md) ｜ [📄 テキスト](../text/java-silver/06-19-summary.md)

### 問1（通し #62）【選択】

実行時に一度だけ呼び出される静的初期化のことを何と呼ぶか？

- A. コンストラクタ
- B. staticイニシャライザ
- C. finalize()メソッド
- D. インスタンス化

<details><summary>答えと解説</summary>

**答え:** B. staticイニシャライザ

staticイニシャライザはクラス読み込み時に一度だけ実行される静的初期化処理です。

</details>

### 問2（通し #63）【穴埋め】

インスタンス化したオブジェクトの初期化を行う [ ____ ] は、クラス名と同じ名前でなければならない。

<details><summary>答えと解説</summary>

**答え:** コンストラクタ

コンストラクタはオブジェクト生成時の初期化を行い、クラス名と同一の名称で定義します。

</details>

## 7-1. ポイント（第7回）

> 復習リンク: [📘 単元勉強ノート](../notes/java-silver/07-01-point.md) ｜ [📄 テキスト](../text/java-silver/07-01-point.md)

### 問1（通し #64）【選択】

第6章「継承、ポリモフィズム」で学ぶ主要ポイントに含まれないものはどれか？

- A. オーバーロードとオーバーライド
- B. 抽象クラスとインタフェース
- C. 型変換、キャスト
- D. 例外処理（try-catch）

<details><summary>答えと解説</summary>

**答え:** D. 例外処理（try-catch）

第6章のポイントは「継承」「オーバーロード」「オーバーライド」「抽象クラス」「インタフェース」「型変換、キャスト」です。例外処理は後続の章で学びます。

</details>

## 7-2. クラスの継承（第7回）

> 復習リンク: [📘 単元勉強ノート](../notes/java-silver/07-02-class-inheritance.md) ｜ [📄 テキスト](../text/java-silver/07-02-class-inheritance.md)

### 問1（通し #65）【穴埋め】

Javaでクラスを継承する際、サブクラス名の後ろに記述するキーワードは [ ____ ] である。

<details><summary>答えと解説</summary>

**答え:** extends

`class サブクラス名 extends スーパークラス名 {}` のように `extends` を使用します。

</details>

### 問2（通し #66）【選択】

Javaのクラス継承に関する記述として正しいものはどれか？

- A. 1つのサブクラスで複数のスーパークラスを同時に継承できる
- B. finalキーワードが付いたクラスはサブクラスを作成できない
- C. サブクラスのインスタンス化時、スーパークラスのコンストラクタは呼ばれない
- D. あるクラスを継承したクラスをさらに継承することはできない

<details><summary>答えと解説</summary>

**答え:** B. finalキーワードが付いたクラスはサブクラスを作成できない

Javaでは多重継承は不可、多段継承は可、`final`クラスは継承不可、またサブクラス生成時はスーパークラスの引数なしコンストラクタが先に自動呼び出しされます。

</details>

### 問3（通し #67）【記述】

サブクラスをインスタンス化したとき、スーパークラスとサブクラスのコンストラクタはどの順序で実行されるか説明しなさい。

<details><summary>答えと解説</summary>

**答え:** まずスーパークラスの引数なしコンストラクタが自動的に呼び出され、その後にサブクラスのコンストラクタが実行される。

Sample6_1.javaの例では `new Dogs()` を実行すると、先に `Animal()` の「動物を登録しました。」が出力され、次に `Dogs()` の「犬が登録されました。」が出力されます。

</details>

## 7-3. オーバーロード（第7回）

> 復習リンク: [📘 単元勉強ノート](../notes/java-silver/07-03-overload.md) ｜ [📄 テキスト](../text/java-silver/07-03-overload.md)

### 問1（通し #68）【選択】

メソッドのオーバーロードが成立する条件として正しいものはどれか？

- A. メソッド名と引数が同じで、戻り値の型だけが異なる
- B. 1つのクラス内でメソッド名が同じで、引数の型または数が異なる
- C. スーパークラスとサブクラスでメソッド名・引数・戻り値がすべて同じ
- D. 引数名だけが異なり、引数の型と数が同じ

<details><summary>答えと解説</summary>

**答え:** B. 1つのクラス内でメソッド名が同じで、引数の型または数が異なる

オーバーロードは引数の型・数（または並び順）で区別されます。戻り値の型だけが異なる場合はコンパイルエラーになります。

</details>

### 問2（通し #69）【穴埋め】

通常のメソッドだけでなく、インスタンス生成時に呼ばれる [ ____ ] でも引数の数や型を変えてオーバーロードできる。

<details><summary>答えと解説</summary>

**答え:** コンストラクタ

Sample6_3.javaのように、`Car3()`, `Car3(String c)`, `Car3(String c, int n)` と複数定義できます。

</details>

## 7-4. オーバーライド（第7回）

> 復習リンク: [📘 単元勉強ノート](../notes/java-silver/07-04-override.md) ｜ [📄 テキスト](../text/java-silver/07-04-override.md)

### 問1（通し #70）【選択】

オーバーライドに関する記述として誤っているものはどれか？

- A. スーパークラスのインスタンスメソッドをサブクラスで再定義する
- B. @Overrideアノテーションを付与するとオーバーライドの間違いを検出できる
- C. スーパークラスのfinalメソッドもサブクラスでオーバーライドできる
- D. メソッド名・引数の型・引数の数・戻り値の型を合わせる必要がある

<details><summary>答えと解説</summary>

**答え:** C. スーパークラスのfinalメソッドもサブクラスでオーバーライドできる

スーパークラス側のメソッドに `final` キーワードが付いている場合、サブクラスでオーバーライドすることはできません。

</details>

### 問2（通し #71）【穴埋め】

オーバーライドの記述ミスをコンパイル時に検出するために付与するアノテーションは [ ____ ] である。

<details><summary>答えと解説</summary>

**答え:** @Override

`@Override` をメソッドの前に記述すると、実際にスーパークラスのメソッドをオーバーライドしていない場合にコンパイルエラーで知らせてくれます。

</details>

## 7-5. final修飾子（第7回）

> 復習リンク: [📘 単元勉強ノート](../notes/java-silver/07-05-final-modifier.md) ｜ [📄 テキスト](../text/java-silver/07-05-final-modifier.md)

### 問1（通し #72）【選択】

`final`修飾子の適用対象と意味の組み合わせとして正しいものはどれか？

- A. クラス：インスタンス化禁止 / 変数：参照禁止 / メソッド：呼び出し禁止
- B. クラス：継承禁止 / 変数：値の変更不可（定数化） / メソッド：オーバーライド禁止
- C. クラス：オーバーロード禁止 / 変数：デフォルト値無効 / メソッド：引数変更禁止
- D. クラス：パッケージ外公開禁止 / 変数：static化 / メソッド：継承禁止

<details><summary>答えと解説</summary>

**答え:** B. クラス：継承禁止 / 変数：値の変更不可（定数化） / メソッド：オーバーライド禁止

`final`は対象ごとに「クラス＝継承禁止」「変数＝定数化」「メソッド＝オーバーライド禁止」を意味します。

</details>

### 問2（通し #73）【穴埋め】

メソッドに `final` 修飾子を付けると、サブクラスでの [ ____ ] が禁止される。

<details><summary>答えと解説</summary>

**答え:** オーバーライド

`final`メソッドはサブクラスで再定義（オーバーライド）させたくない場合に使用します。

</details>

## 7-6. super（第7回）

> 復習リンク: [📘 単元勉強ノート](../notes/java-silver/07-06-super.md) ｜ [📄 テキスト](../text/java-silver/07-06-super.md)

### 問1（通し #74）【選択】

`super()` に関する記述として正しいものはどれか？

- A. コンストラクタ内のどこに記述してもよい
- B. staticメソッド内でも使用できる
- C. サブクラスのコンストラクタの先頭に記述しなければならない
- D. 省略した場合、スーパークラスのコンストラクタは呼ばれない

<details><summary>答えと解説</summary>

**答え:** C. サブクラスのコンストラクタの先頭に記述しなければならない

`super()` はコンストラクタの1行目（先頭）以外に書くとコンパイルエラーになります。また `static` メソッド内では使えません。

</details>

### 問2（通し #75）【穴埋め】

Javaのすべてのクラスは暗黙的に [ ____ ] クラスを継承している。

<details><summary>答えと解説</summary>

**答え:** java.lang.Object

明示的に `extends` を書かないクラスも含め、すべてのクラスは `java.lang.Object` のサブクラスです。

</details>

### 問3（通し #76）【記述】

サブクラスで `getName()` をオーバーライドした際、その中からスーパークラスの `getName()` を呼び出す記述を書きなさい。

<details><summary>答えと解説</summary>

**答え:** super.getName();

`super.メソッド名()` を使うことで、オーバーライドされたスーパークラス側のメソッドを呼び出せます。

</details>

## 7-7. this（第7回）

> 復習リンク: [📘 単元勉強ノート](../notes/java-silver/07-07-this.md) ｜ [📄 テキスト](../text/java-silver/07-07-this.md)

### 問1（通し #77）【選択】

`this()` を使用して同一クラス内の別コンストラクタを呼び出す際のルールとして正しいものはどれか？

- A. コンストラクタの一番初めに記述しなければならない
- B. 通常のインスタンスメソッド内からも呼び出せる
- C. コンストラクタの最後なら記述できる
- D. `super()` と同じコンストラクタ内で両方同時に呼び出せる

<details><summary>答えと解説</summary>

**答え:** A. コンストラクタの一番初めに記述しなければならない

`this()` も `super()` と同様に、コンストラクタ定義内の先頭に記述する必要があります。

</details>

### 問2（通し #78）【穴埋め】

メソッドの引数 `name` とインスタンス変数 `name` が同名のとき、インスタンス変数側を明示するには [ ____ ] と記述する。

<details><summary>答えと解説</summary>

**答え:** this.name

`this.name = name;` のように書くことで、左辺がインスタンス変数、右辺が引数であることを明確にできます。

</details>

## 7-8. 抽象クラス（第7回）

> 復習リンク: [📘 単元勉強ノート](../notes/java-silver/07-08-abstract-class.md) ｜ [📄 テキスト](../text/java-silver/07-08-abstract-class.md)

### 問1（通し #79）【選択】

抽象クラスおよび抽象メソッドの記述としてコンパイルエラーにならないものはどれか？

- A. `class abstract Sample { }`
- B. `abstract void show() { }`
- C. `abstract void show();`
- D. `Sample s = new AbstractSample();`

<details><summary>答えと解説</summary>

**答え:** C. `abstract void show();`

抽象メソッドは `{}` を書かず `;` で終えます。`abstract` は `class` の前に置き、抽象クラス自体は直接インスタンス化できません。

</details>

### 問2（通し #80）【穴埋め】

抽象クラスを `extends` で継承した具象サブクラスでは、抽象クラス内のすべての抽象メソッドを [ ____ ] して実装する必要がある。

<details><summary>答えと解説</summary>

**答え:** オーバーライド

抽象メソッドを1つでもオーバーライドし忘れると、具象サブクラスとしてはコンパイルエラーになります。

</details>

### 問3（通し #81）【記述】

抽象クラスは直接インスタンス化できないが、コンストラクタを定義することはできるか？また、それはいつ呼ばれるか答えなさい。

<details><summary>答えと解説</summary>

**答え:** 定義できる。抽象クラスを継承したサブクラスをインスタンス化したときに、スーパークラスのコンストラクタとして呼び出される。

Sample6_10.javaのように、`Car a1 = new CarA();` を実行すると、まず抽象クラス `Car` のコンストラクタが実行されます。

</details>

## 7-9. インタフェース（第8回）

> 復習リンク: [📘 単元勉強ノート](../notes/java-silver/07-09-interface.md) ｜ [📄 テキスト](../text/java-silver/07-09-interface.md)

### 問1（通し #82）【選択】

インタフェース内で宣言した変数に暗黙的に付与される修飾子の組み合わせとして正しいものはどれか？

- A. public static final
- B. public abstract
- C. private static final
- D. protected final

<details><summary>答えと解説</summary>

**答え:** A. public static final

インタフェース内の変数は暗黙的に public static final となり定数として扱われるため、宣言時に初期化しないとコンパイルエラーになります。

</details>

### 問2（通し #83）【穴埋め】

クラスがインタフェースを実装する際は [ ____ ] キーワードを使用し、オーバーライドしたメソッドには必ず public 修飾子を付ける。

<details><summary>答えと解説</summary>

**答え:** implements

class MyClass implements InterfaceA, InterfaceB {} のように implements を使用します。

</details>

### 問3（通し #84）【選択】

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

> 復習リンク: [📘 単元勉強ノート](../notes/java-silver/07-10-type-conversion.md) ｜ [📄 テキスト](../text/java-silver/07-10-type-conversion.md)

### 問1（通し #85）【選択】

基本データ型の「暗黙的な型変換」の方向として正しいものはどれか？

- A. 格納領域が狭い型から広い型へ（例: int → double）
- B. 格納領域が広い型から狭い型へ（例: double → int）
- C. boolean型からint型へ
- D. どの基本データ型同士でも自動で変換される

<details><summary>答えと解説</summary>

**答え:** A. 格納領域が狭い型から広い型へ（例: int → double）

暗黙的な型変換はデータが失われない広い型（byte → short/char → int → long → float → double）の方向へ自動で行われます。

</details>

### 問2（通し #86）【穴埋め】

オブジェクト参照型の型変換が行えるのは、[ ____ ] 関係または実装関係にある型同士のみである。

<details><summary>答えと解説</summary>

**答え:** 継承

無関係なクラス同士ではオブジェクト参照型の型変換は行えません。

</details>

## 7-11. 基本データ型の型変換（第8回）

> 復習リンク: [📘 単元勉強ノート](../notes/java-silver/07-11-primitive-type-conversion.md) ｜ [📄 テキスト](../text/java-silver/07-11-primitive-type-conversion.md)

### 問1（通し #87）【選択】

次のうち、暗黙的な型変換が可能（コンパイルエラーにならない）なものはどれか？

- A. char → int
- B. double → float
- C. boolean → int
- D. int → short

<details><summary>答えと解説</summary>

**答え:** A. char → int

charはint, long, float, doubleへ暗黙的に拡大変換できます。double→floatやint→shortは縮小方向のためキャストが必要で、booleanは変換できません。

</details>

### 問2（通し #88）【穴埋め】

double d = 2.5; を int型へ明示的にキャストして変数 n に代入すると、n の値は [ ____ ] になる。

<details><summary>答えと解説</summary>

**答え:** 2

doubleからintへのキャストでは小数点以下（0.5）が切り捨てられ、2になります。

</details>

## 7-12. オブジェクト参照型の型変換（第8回）

> 復習リンク: [📘 単元勉強ノート](../notes/java-silver/07-12-reference-type-conversion.md) ｜ [📄 テキスト](../text/java-silver/07-12-reference-type-conversion.md)

### 問1（通し #89）【選択】

スーパークラス型変数にサブクラスのインスタンスを代入した場合（School s1 = new Students();）の挙動として正しいものはどれか？

- A. オーバーライドされたメソッドを呼ぶとサブクラス側の処理が実行される
- B. サブクラスで独自に追加したメソッドもそのまま呼び出せる
- C. 暗黙的型変換はできず必ずキャストが必要になる
- D. 抽象クラス型の変数には代入できない

<details><summary>答えと解説</summary>

**答え:** A. オーバーライドされたメソッドを呼ぶとサブクラス側の処理が実行される

オーバーライドされたメソッドは実体（サブクラス）側が優先して呼ばれます。ただし、スーパークラスにない独自メソッドはそのままでは呼べません。

</details>

### 問2（通し #90）【穴埋め】

実装クラスのオブジェクトをインタフェース型の変数に代入する型変換は [ ____ ] 的な型変換として行われる。

<details><summary>答えと解説</summary>

**答え:** 暗黙

実装クラス→インタフェース、サブクラス→スーパークラスの方向は暗黙的な型変換が可能です。

</details>

## 7-13. オブジェクト参照型のキャスト（第8回）

> 復習リンク: [📘 単元勉強ノート](../notes/java-silver/07-13-reference-type-casting.md) ｜ [📄 テキスト](../text/java-silver/07-13-reference-type-casting.md)

### 問1（通し #91）【穴埋め】

Subject s1 = new BlueSchool(); の変数 s1 を BlueSchool 型にキャストして変数 bs1 に代入するには、BlueSchool bs1 = [ ____ ] s1; と記述する。

<details><summary>答えと解説</summary>

**答え:** (BlueSchool)

参照型のキャストは (変換したい型) 変換元の変数 の形式で記述します。

</details>

### 問2（通し #92）【選択】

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

> 復習リンク: [📘 単元勉強ノート](../notes/java-silver/07-14-wrapper-classes.md) ｜ [📄 テキスト](../text/java-silver/07-14-wrapper-classes.md)

### 問1（通し #93）【選択】

基本データ型の int と char に対応するラッパークラスの組み合わせとして正しいものはどれか？

- A. Integer と Character
- B. Int と Char
- C. Integer と Char
- D. Int と Character

<details><summary>答えと解説</summary>

**答え:** A. Integer と Character

int は Integer、char は Character が対応するラッパークラスです。その他の6型は先頭を大文字にした名前（Byte, Short, Long, Float, Double, Boolean）です。

</details>

### 問2（通し #94）【穴埋め】

String型の文字列を double 型に変換するには、Double.[ ____ ](str) を呼び出す。

<details><summary>答えと解説</summary>

**答え:** parseDouble

ラッパークラス.parseXXX(String s) の構文に従い、double型への変換は Double.parseDouble() を使用します。

</details>

## 7-15. 文字列型のキャスト（第8回）

> 復習リンク: [📘 単元勉強ノート](../notes/java-silver/07-15-string-type-casting.md) ｜ [📄 テキスト](../text/java-silver/07-15-string-type-casting.md)

### 問1（通し #95）【選択】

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

> 復習リンク: [📘 単元勉強ノート](../notes/java-silver/07-16-java-api.md) ｜ [📄 テキスト](../text/java-silver/07-16-java-api.md)

### 問1（通し #96）【選択】

String obj1 = new String("こんにちは"); String obj2 = new String("こんにちは"); のとき、obj1 == obj2 と obj1.equals(obj2) の結果の組み合わせとして正しいものはどれか？

- A. obj1 == obj2 は false、obj1.equals(obj2) は true
- B. 両方とも true
- C. 両方とも false
- D. obj1 == obj2 は true、obj1.equals(obj2) は false

<details><summary>答えと解説</summary>

**答え:** A. obj1 == obj2 は false、obj1.equals(obj2) は true

new String() で別オブジェクトを生成しているため、参照先を比べる == は false、文字列内容を比べる equals() は true になります。

</details>

### 問2（通し #97）【穴埋め】

Math.[ ____ ]() メソッドは、0.0以上 1.0未満の double 型の乱数を返す。

<details><summary>答えと解説</summary>

**答え:** random

Math.random() は 0.0 <= 値 < 1.0 の範囲の double 値を返します。

</details>

### 問3（通し #98）【選択】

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

> 復習リンク: [📘 単元勉強ノート](../notes/java-silver/07-17-summary.md) ｜ [📄 テキスト](../text/java-silver/07-17-summary.md)

### 問1（通し #99）【選択】

「スーパークラスのインスタンスメソッドをサブクラスで再定義すること」を指す用語はどれか？

- A. オーバーライド
- B. オーバーロード
- C. キャスト
- D. インスタンス化

<details><summary>答えと解説</summary>

**答え:** A. オーバーライド

継承先（サブクラス）での再定義がオーバーライド、同一クラス内での引数違いの多重定義がオーバーロードです。

</details>

### 問2（通し #100）【穴埋め】

実行中のオブジェクト自身を表す参照変数は [ ____ ] であり、サブクラスからスーパークラスへアクセスするキーワードは super である。

<details><summary>答えと解説</summary>

**答え:** this

this は自オブジェクト、super はスーパークラスを参照するために使います。

</details>

## 8. 例外処理（第9回）

> 復習リンク: [📘 単元勉強ノート](../notes/java-silver/08-exception-handling.md) ｜ [📄 テキスト](../text/java-silver/08-exception-handling.md)

### 問1（通し #101）【選択】

次の例外クラスのうち、コンパイル時に例外処理（try-catch または throws）が必須である「チェックされる例外（checked例外）」はどれか？

- A. NullPointerException
- B. ArithmeticException
- C. IOException
- D. StackOverflowError

<details><summary>答えと解説</summary>

**答え:** C. IOException

IOExceptionはRuntimeException以外のExceptionのサブクラスであり、checked例外です。A・BはRuntimeException系、DはError系のためunchecked例外です。

</details>

### 問2（通し #102）【選択】

複数のcatchブロックを記述する際、継承関係にある例外クラス（例：ArrayIndexOutOfBoundsException と IndexOutOfBoundsException）の正しい記述順はどれか？

- A. スーパークラスを先に、サブクラスを後に記述する
- B. サブクラスを先に、スーパークラスを後に記述する
- C. どちらの順番でもコンパイルできる
- D. 継承関係のある例外は複数catchに記述できない

<details><summary>答えと解説</summary>

**答え:** B. サブクラスを先に、スーパークラスを後に記述する

catchは上から順に評価されるため、スーパークラスを先に書くとサブクラスのcatchに到達できずコンパイルエラーになります。

</details>

### 問3（通し #103）【穴埋め】

try-catch-finally構造において、finallyブロックの実行前に [ ____ ] メソッドが呼び出された場合は、finallyブロックは実行されない。

<details><summary>答えと解説</summary>

**答え:** System.exit()

System.exit()はJVM自体を終了させるため、後続のfinallyブロックは実行されません。

</details>

### 問4（通し #104）【選択】

スーパークラスのメソッド `public void someMethod() throws IOException` をサブクラスでオーバーライドするとき、コンパイルエラーになる宣言はどれか？

- A. public void someMethod() {}
- B. public void someMethod() throws FileNotFoundException {}
- C. public void someMethod() throws RuntimeException {}
- D. public void someMethod() throws Exception {}

<details><summary>答えと解説</summary>

**答え:** D. public void someMethod() throws Exception {}

オーバーライド時は親メソッドの例外（IOException）と同じかサブクラス（FileNotFoundException）、throws省略、またはRuntimeException系のみ許可されます。スーパークラスであるExceptionはNGです。

</details>

### 問5（通し #105）【記述】

マルチキャッチで `catch (FileNotFoundException | IOException e)` と記述するとコンパイルエラーになる理由を簡潔に述べよ。

<details><summary>答えと解説</summary>

**答え:** FileNotFoundExceptionとIOExceptionは継承関係にあるため、マルチキャッチで列記できないから。

マルチキャッチ（`|` 区切り）では、継承関係にある例外クラスを並べて記述することは禁止されています。

</details>

## 9. ラムダ式（第9回）

> 復習リンク: [📘 単元勉強ノート](../notes/java-silver/09-lambda-expressions.md) ｜ [📄 テキスト](../text/java-silver/09-lambda-expressions.md)

### 問1（通し #106）【選択】

関数型インタフェースの定義として正しいものはどれか？

- A. メソッドを1つだけ持つインタフェース（default/staticメソッドも不可）
- B. 抽象メソッドが1つだけ定義されているインタフェース（default/staticメソッドは複数可）
- C. abstractクラスを継承したインタフェース
- D. 引数が1つだけのメソッドを持つインタフェース

<details><summary>答えと解説</summary>

**答え:** B. 抽象メソッドが1つだけ定義されているインタフェース（default/staticメソッドは複数可）

関数型インタフェースは抽象メソッドが1つだけのインタフェースです。defaultメソッドやstaticメソッド、Objectクラスのpublicメソッドは含まれていても構いません。

</details>

### 問2（通し #107）【選択】

次のラムダ式の記述のうち、コンパイルエラーになるものはどれか？

- A. Predicate<String> p = (String t) -> { return t.equals("Hello"); };
- B. Predicate<String> p = (t) -> t.equals("Hello");
- C. Predicate<String> p = t -> t.equals("Hello");
- D. Predicate<String> p = String t -> t.equals("Hello");

<details><summary>答えと解説</summary>

**答え:** D. Predicate<String> p = String t -> t.equals("Hello");

引数の `()` を省略できるのは引数が1つだけのときで、その場合は引数の型名も必ず省略する必要があります。

</details>

### 問3（通し #108）【穴埋め】

ラムダ式の処理内容がreturn文1行だけの場合、中括弧 `{}` と [ ____ ] キーワードは必ず両方同時に省略する必要がある。

<details><summary>答えと解説</summary>

**答え:** return

`{}` だけ、または `return` だけの片方省略はコンパイルエラーになります。

</details>

### 問4（通し #109）【選択】

メソッド内に定義するローカルクラスから、そのメソッド内のローカル変数 `y` にアクセスする場合のルールとして正しいものはどれか（JDK 8以降）？

- A. どんなローカル変数でも自由に参照・変更できる
- B. final指定されているか、値が変更されない（事実上final）変数であれば参照できる
- C. static修飾子が付いたローカル変数のみ参照できる
- D. ローカル変数には一切アクセスできない

<details><summary>答えと解説</summary>

**答え:** B. final指定されているか、値が変更されない（事実上final）変数であれば参照できる

JDK 8以降はfinal指定がなくても値が変更されなければ事実上finalとみなされてアクセスできますが、値を変更するとコンパイルエラーになります。

</details>

### 問5（通し #110）【記述】

匿名クラスとラムダ式で、`Predicate<String>` の `test` メソッドを「引数が "Hello" と等しいか判定する」処理として最も短いラムダ式で記述せよ。

<details><summary>答えと解説</summary>

**答え:** Predicate<String> pre = t -> t.equals("Hello");

引数が1つなので型名と `()` を省略し、処理がreturn文1行なので `{}` と `return` を同時に省略して `t -> t.equals("Hello")` と書けます。

</details>

## 10. Java 8 のAPI（第10回）

> 復習リンク: [📘 単元勉強ノート](../notes/java-silver/10-java-8-api.md) ｜ [📄 テキスト](../text/java-silver/10-java-8-api.md)

### 問1（通し #111）【選択】

LocalDate date = new LocalDate(2024, 1, 1); をコンパイル・実行したときの結果として正しいものはどれか？

- A. 2024-01-01 のインスタンスが生成される
- B. コンパイルエラーになる
- C. 実行時エラーになる
- D. null が代入される

<details><summary>答えと解説</summary>

**答え:** B. コンパイルエラーになる

LocalDate/LocalTime/LocalDateTimeはnewで直接インスタンス化できずコンパイルエラーになります。LocalDate.of(2024, 1, 1)を使用します。

</details>

### 問2（通し #112）【選択】

LocalDate d = LocalDate.of(2016, 12, 31); d.plusDays(1); System.out.println(d); の出力結果として正しいものはどれか？

- A. 2017-01-01
- B. 2016-12-31
- C. 2016-12-32
- D. 実行時エラー

<details><summary>答えと解説</summary>

**答え:** B. 2016-12-31

LocalDateは不変（イミュータブル）オブジェクトであるため、plusDays(1)の戻り値を受け取らない限り元の変数dの値は2016-12-31のまま変わりません。

</details>

### 問3（通し #113）【穴埋め】

LocalTime.of(24, 0) のように時刻として不自然な数値を指定した場合、コンパイルは通るが [ ____ ] エラーが発生する。

<details><summary>答えと解説</summary>

**答え:** 実行時

引数の型はintで正しいためコンパイルは通りますが、24時・65分・13月・32日などの不正値は実行時エラーになります。

</details>

### 問4（通し #114）【選択】

DateTimeFormatterクラスが所属するパッケージはどれか？

- A. java.time
- B. java.time.format
- C. java.util
- D. java.text

<details><summary>答えと解説</summary>

**答え:** B. java.time.format

DateTimeFormatterはjava.timeではなくjava.time.formatパッケージに所属します。

</details>

## 11. Java 11 追加内容（第10回）

> 復習リンク: [📘 単元勉強ノート](../notes/java-silver/11-java-11-additions.md) ｜ [📄 テキスト](../text/java-silver/11-java-11-additions.md)

### 問1（通し #115）【選択】

ローカル変数の型推論 var を用いた記述のうち、コンパイルエラーにならないものはどれか？

- A. var a = null;
- B. var b; b = 10;
- C. final var c = 123;
- D. var final d = 456;

<details><summary>答えと解説</summary>

**答え:** C. final var c = 123;

varは初期化必須かつnull不可であり、finalを付ける場合は var の左側に記述します。

</details>

### 問2（通し #116）【選択】

可変長引数のメソッド定義として正しいものはどれか？

- A. void method(int... a, String s) {}
- B. void method(String... s, int... a) {}
- C. void method(String s, int... a) {}
- D. void method(int a...) {}

<details><summary>答えと解説</summary>

**答え:** C. void method(String s, int... a) {}

可変長引数は「データ型... 変数名」で記述し、1メソッドにつき1つまで・必ず引数リストの最後に配置します。

</details>

### 問3（通し #117）【穴埋め】

すべてのモジュールは、java.langやjava.utilなどを含む [ ____ ] モジュールを暗黙的に requires している。

<details><summary>答えと解説</summary>

**答え:** java.base

java.baseはすべてのモジュールが暗黙的に依存する基本モジュールです。

</details>

### 問4（通し #118）【選択】

module-info.class を持たず、モジュールパス（--module-path）上に配置されたモジュールの名称はどれか？

- A. 名前付きモジュール
- B. 自動モジュール
- C. 無名モジュール
- D. 暗黙モジュール

<details><summary>答えと解説</summary>

**答え:** B. 自動モジュール

module-info.classがなくモジュールパス上にあるのが自動モジュール、クラスパス上にあるのが無名モジュールです。

</details>

## 12. Java 17 追加内容（第10回）

> 復習リンク: [📘 単元勉強ノート](../notes/java-silver/12-java-17-additions.md) ｜ [📄 テキスト](../text/java-silver/12-java-17-additions.md)

### 問1（通し #119）【選択】

Java 17のswitch式において、caseブロック内で複数の処理を行った後に値を返すために使用するキーワードはどれか？

- A. return
- B. break
- C. yield
- D. continue

<details><summary>答えと解説</summary>

**答え:** C. yield

switch式のブロック {} 内から値を返すには yield を使用します。breakで値を返そうとするとコンパイルエラーになります。

</details>

### 問2（通し #120）【選択】

シールクラス sealed class A permits B {} を継承するサブクラスBの宣言として、コンパイルエラーになるものはどれか？

- A. final class B extends A {}
- B. non-sealed class B extends A {}
- C. sealed class B extends A permits C {}
- D. class B extends A {}

<details><summary>答えと解説</summary>

**答え:** D. class B extends A {}

シールクラスのサブクラスには final / sealed / non-sealed のいずれかを必ず指定する必要があります。

</details>

### 問3（通し #121）【穴埋め】

テキストブロックにおいて、行末に [ ____ ] を記述するとその行の改行を入れずに次の行と連結することができる。

<details><summary>答えと解説</summary>

**答え:** \

行末のバックスラッシュ（\）は改行を抑制して次行と連結し、\s は末尾の空白1文字を明示的に出力します。

</details>

### 問4（通し #122）【選択】

レコードクラスのコンパクトコンストラクタに関する説明として正しいものはどれか？

- A. 通常のクラスでも使用できる
- B. 標準コンストラクタと両方同時に定義できる
- C. this.name = name; のように直接コンポーネントフィールドへ代入するとコンパイルエラーになる
- D. 引数リストを必ず省略せずに記述する必要がある

<details><summary>答えと解説</summary>

**答え:** C. this.name = name; のように直接コンポーネントフィールドへ代入するとコンパイルエラーになる

コンパクトコンストラクタはレコード専用で、引数リストを省略し仮引数を書き換えます。this.への直接代入はコンパイルエラーになります。

</details>

### 問5（通し #123）【選択】

Object obj = "hello"; に対して、コンパイルエラーになるinstanceofパターンマッチングはどれか？

- A. if (obj instanceof String s) {}
- B. if (obj instanceof String s && s.length() > 0) {}
- C. if (obj instanceof Object s) {}
- D. if (!(obj instanceof String s)) { return; }

<details><summary>答えと解説</summary>

**答え:** C. if (obj instanceof Object s) {}

Object型の変数に対して instanceof Object s のように常にマッチする比較はコンパイルエラーになります。

</details>
