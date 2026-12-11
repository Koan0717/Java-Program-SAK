# 📝 第6回：[Java Silver] クラス2 確認問題

> [📚 総合目次](../../README.md) ｜ [📗 第6回 まとめノート](../../notes/by-lesson/lesson-06.md)
- 収録単元: 14 単元 ／ 問題数: **31 問**
- 答えと解説は `<details>` をクリックすると開きます。

## 6-6. インスタンス化（第6回）

> 復習リンク: [📘 単元勉強ノート](../../notes/java-silver/06-06-instantiation.md) ｜ [📄 テキスト](../../text/java-silver/06-06-instantiation.md)

### 問1（通し #1）【穴埋め】

`Car` クラスをインスタンス化して参照変数 `car1` に代入するには、`Car car1 = [ ____ ] Car();` と記述する。

<details><summary>答えと解説</summary>

**答え:** new

クラスのインスタンス化には `new` キーワードを使用します。

</details>

### 問2（通し #2）【選択】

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

> 復習リンク: [📘 単元勉強ノート](../../notes/java-silver/06-07-variable-scope.md) ｜ [📄 テキスト](../../text/java-silver/06-07-variable-scope.md)

### 問1（通し #3）【選択】

`add()` メソッド内で宣言したローカル変数 `int y = 5;` を、同じクラス内の別メソッド `scopeSample()` から参照した場合どうなるか？

- A. スコープ外のためコンパイルエラーになる
- B. 5 が出力される
- C. デフォルト値の 0 が出力される
- D. 実行時に NullPointerException が発生する

<details><summary>答えと解説</summary>

**答え:** A. スコープ外のためコンパイルエラーになる

メソッド内で宣言されたローカル変数のスコープはそのメソッドブロック内のみのため、別メソッドからはアクセスできません。

</details>

### 問2（通し #4）【穴埋め】

変数を宣言した位置によって決まる、その変数にアクセスできる有効範囲のことを [ ____ ] という。

<details><summary>答えと解説</summary>

**答え:** スコープ

変数の有効範囲を「スコープ」と呼びます。

</details>

## 6-8. コンストラクタ（第6回）

> 復習リンク: [📘 単元勉強ノート](../../notes/java-silver/06-08-constructors.md) ｜ [📄 テキスト](../../text/java-silver/06-08-constructors.md)

### 問1（通し #5）【選択】

コンストラクタの定義ルールとして正しいものはどれか？

- A. クラス名と同じ名前にし、戻り値の型（void含む）は記述しない
- B. 戻り値の型には必ず void を記述する
- C. コンストラクタ名は任意の名前を付けられる
- D. 1つのクラスにコンストラクタは1つしか定義できない

<details><summary>答えと解説</summary>

**答え:** A. クラス名と同じ名前にし、戻り値の型（void含む）は記述しない

コンストラクタはクラス名と同名で、戻り値の型（voidも不可）を記述しません。またオーバーロードにより複数定義できます。

</details>

### 問2（通し #6）【穴埋め】

クラスをインスタンス化する際に必ず呼び出され、オブジェクトの初期化を行うブロックを [ ____ ] という。

<details><summary>答えと解説</summary>

**答え:** コンストラクタ

コンストラクタは `new` によるインスタンス化と同時に実行されます。

</details>

## 6-9. デフォルトコンストラクタ（第6回）

> 復習リンク: [📘 単元勉強ノート](../../notes/java-silver/06-09-default-constructor.md) ｜ [📄 テキスト](../../text/java-silver/06-09-default-constructor.md)

### 問1（通し #7）【選択】

クラス `Car2` に引数ありコンストラクタ `public Car2(String c, int n, double g)` のみを定義した場合、`new Car2()` を実行しようとするとどうなるか？

- A. コンパイルエラーになる
- B. デフォルトコンストラクタが自動で呼ばれる
- C. すべてのフィールドがnull/0で初期化される
- D. 実行時例外が発生する

<details><summary>答えと解説</summary>

**答え:** A. コンパイルエラーになる

コンストラクタを1つでも明示的に定義するとデフォルトコンストラクタは自動生成されないため、引数なしコンストラクタ呼び出しはコンパイルエラーになります。

</details>

### 問2（通し #8）【穴埋め】

クラスにコンストラクタが1つも記述されていない場合、コンパイル時に自動生成される引数・処理なしのコンストラクタを [ ____ ] という。

<details><summary>答えと解説</summary>

**答え:** デフォルトコンストラクタ

コンストラクタ未定義時にコンパイラが自動生成するのがデフォルトコンストラクタです。

</details>

## 6-10. staticイニシャライザ（第6回）

> 復習リンク: [📘 単元勉強ノート](../../notes/java-silver/06-10-static-initializer.md) ｜ [📄 テキスト](../../text/java-silver/06-10-static-initializer.md)

### 問1（通し #9）【選択】

staticイニシャライザを持つクラス `TestClass` を4回 `new TestClass(...)` した場合、staticイニシャライザは何回実行されるか？

- A. 1回だけ実行される
- B. 4回実行される
- C. 0回（明示的に呼ばないと実行されない）
- D. コンパイルエラーになる

<details><summary>答えと解説</summary>

**答え:** A. 1回だけ実行される

staticイニシャライザはクラスが初めて参照されたときに一度だけ実行されます。

</details>

### 問2（通し #10）【穴埋め】

クラスが初めて参照されたときに一度だけ実行される `static { ... }` ブロックを [ ____ ]（または静的初期化）という。

<details><summary>答えと解説</summary>

**答え:** staticイニシャライザ

staticイニシャライザはクラスのロード・初回参照時に1度だけ実行されます。

</details>

## 6-11. ガベージコレクション（第6回）

> 復習リンク: [📘 単元勉強ノート](../../notes/java-silver/06-11-garbage-collection.md) ｜ [📄 テキスト](../../text/java-silver/06-11-garbage-collection.md)

### 問1（通し #11）【選択】

ガベージコレクションに関する説明として正しいものはどれか？

- A. System.gc() を呼び出すとガベージコレクタの実行を促せるが、実行タイミングを完全に制御することはできない
- B. 参照変数に null を代入した瞬間に必ずメモリが解放される
- C. 基本データ型の変数もガベージコレクションの対象になる
- D. Runtime rt = new Runtime(); でRuntimeオブジェクトを生成して rt.gc() を呼ぶ

<details><summary>答えと解説</summary>

**答え:** A. System.gc() を呼び出すとガベージコレクタの実行を促せるが、実行タイミングを完全に制御することはできない

GCの実行はJVM任せであり、`System.gc()` や `Runtime.getRuntime().gc()` は実行を「促す」だけです。また `Runtime` は `new` できません。

</details>

### 問2（通し #12）【穴埋め】

JVMの空きメモリ容量を取得するには、`Runtime rt = Runtime.[ ____ ]();` でインスタンスを取得し、`rt.freeMemory()` を呼び出す。

<details><summary>答えと解説</summary>

**答え:** getRuntime

Runtimeクラスは `Runtime.getRuntime()` でインスタンスを取得します。

</details>

## 6-12. finalize()メソッド（第6回）

> 復習リンク: [📘 単元勉強ノート](../../notes/java-silver/06-12-finalize-method.md) ｜ [📄 テキスト](../../text/java-silver/06-12-finalize-method.md)

### 問1（通し #13）【選択】

finalize()メソッドに関する説明として正しいものはどれか？

- A. ガベージコレクタによるオブジェクト破棄寸前に呼び出されるが、厳密な実行タイミングは保証されない
- B. 任意のタイミングで確実に実行させることができるため、リソース解放はfinalize()のみに記述すべきである
- C. private void finalize() としてObjectクラスに定義されている
- D. Objectクラスには定義されていないため、インタフェースを実装する必要がある

<details><summary>答えと解説</summary>

**答え:** A. ガベージコレクタによるオブジェクト破棄寸前に呼び出されるが、厳密な実行タイミングは保証されない

finalize()はjava.lang.Objectに `protected void finalize()` として定義されており、実行タイミングは保証されないため、リソース解放は明示的に呼ぶ実装が推奨されます。

</details>

### 問2（通し #14）【穴埋め】

finalize()メソッドはすべてのクラスのスーパークラスである [ ____ ] クラスに定義されている。

<details><summary>答えと解説</summary>

**答え:** java.lang.Object

すべてのクラスはjava.lang.Objectを継承しており、Objectクラスにfinalize()メソッドが定義されています。

</details>

## 6-13. 基本データ型と参照型の違い（第6回）

> 復習リンク: [📘 単元勉強ノート](../../notes/java-silver/06-13-primitive-vs-reference-types.md) ｜ [📄 テキスト](../../text/java-silver/06-13-primitive-vs-reference-types.md)

### 問1（通し #15）【選択】

int型の変数 `num = 20` をメソッドに渡し、メソッド内で `num += 30` とした場合、呼び出し側の `num` の値はどうなるか？

- A. 20 のまま変わらない
- B. 50 に変更される
- C. コンパイルエラーになる
- D. 0 に初期化される

<details><summary>答えと解説</summary>

**答え:** A. 20 のまま変わらない

int型は基本データ型であり値のコピーが渡されるため、メソッド内での変更は呼び出し側に影響しません。

</details>

### 問2（通し #16）【選択】

`int[] array = {20, 40}` をメソッドに渡し、メソッド内で `array[0] += 30` とした場合、呼び出し側の `array[0]` の値はどうなるか？

- A. 20 のまま変わらない
- B. 50 に変更される
- C. 70 に変更される
- D. 実行時エラーになる

<details><summary>答えと解説</summary>

**答え:** B. 50 に変更される

配列はオブジェクト参照型でありオブジェクトへの参照が渡されるため、メソッド内での要素変更が呼び出し側にも反映されます。

</details>

### 問3（通し #17）【穴埋め】

メソッドの引数に基本データ型を渡すと値の [ ____ ] が渡され、オブジェクト参照型を渡すとオブジェクトへの参照が渡される。

<details><summary>答えと解説</summary>

**答え:** コピー

基本データ型は値のコピーが渡されるため、呼び出し側の変数は変更されません。

</details>

## 6-14. アクセス制御（第6回）

> 復習リンク: [📘 単元勉強ノート](../../notes/java-silver/06-14-access-control.md) ｜ [📄 テキスト](../../text/java-silver/06-14-access-control.md)

### 問1（通し #18）【選択】

別パッケージにあるサブクラスからアクセス可能なメンバのアクセス修飾子の組み合わせはどれか？

- A. public のみ
- B. public と protected
- C. public と protected と デフォルト
- D. すべてのアクセス修飾子

<details><summary>答えと解説</summary>

**答え:** B. public と protected

別パッケージのサブクラスからは public と protected にアクセスできます。デフォルト（指定なし）と private はアクセスできません。

</details>

### 問2（通し #19）【選択】

トップレベルのクラス宣言に指定できるアクセス修飾子はどれか？

- A. public と 指定なし（デフォルト）のみ
- B. public と private のみ
- C. public と protected のみ
- D. 4種類すべて

<details><summary>答えと解説</summary>

**答え:** A. public と 指定なし（デフォルト）のみ

表5-1の通り、クラスに指定できるのは public と指定なし（デフォルト）のみで、protected と private は不可です。

</details>

### 問3（通し #20）【穴埋め】

同一クラス内からのみアクセス可能とする、最も制限が強いアクセス修飾子は [ ____ ] である。

<details><summary>答えと解説</summary>

**答え:** private

private は同一クラス内のみアクセス可能で、他クラスから直接参照するとコンパイルエラーになります。

</details>

## 6-15. Javaパッケージ（第6回）

> 復習リンク: [📘 単元勉強ノート](../../notes/java-silver/06-15-java-packages.md) ｜ [📄 テキスト](../../text/java-silver/06-15-java-packages.md)

### 問1（通し #21）【選択】

`package` 文の記述位置に関するルールとして正しいものはどれか？

- A. ソースファイルの先頭に記述し、その前に書けるのは空白行とコメントのみ
- B. import文の後ろに記述する
- C. クラス宣言の中であればどこでもよい
- D. 1つのソースファイルに複数記述できる

<details><summary>答えと解説</summary>

**答え:** A. ソースファイルの先頭に記述し、その前に書けるのは空白行とコメントのみ

package文は必ずソースファイルの先頭に記述します。空白行とコメントのみpackage文の前に記入できます。

</details>

### 問2（通し #22）【選択】

`package jp.ssie;` に属する `Sample5_13` クラスを、パッケージ階層の最上層が見える `C:\ocjp` から実行する正しいコマンドはどれか？

- A. java Sample5_13
- B. java jp\ssie\Sample5_13
- C. java jp.ssie.Sample5_13
- D. java jp.ssie.Sample5_13.class

<details><summary>答えと解説</summary>

**答え:** C. java jp.ssie.Sample5_13

実行時はパッケージ名とクラス名をピリオド（`.`）で区切って指定します（コンパイル時はパス区切り `\`）。

</details>

### 問3（通し #23）【穴埋め】

ソースファイルに `package` 文を記述しなかった場合、そのクラスは [ ____ ] に属する扱いとなる。

<details><summary>答えと解説</summary>

**答え:** 無名パッケージ

パッケージ化しないクラスは無名パッケージ（デフォルトパッケージ）に属します。

</details>

## 6-16. import文（第6回）

> 復習リンク: [📘 単元勉強ノート](../../notes/java-silver/06-16-import-statement.md) ｜ [📄 テキスト](../../text/java-silver/06-16-import-statement.md)

### 問1（通し #24）【選択】

`package` 文と `import` 文を同じソースファイルに記述する場合の正しい順序とルールはどれか？

- A. package文を先に書き、その後にimport文を書く
- B. import文を先に書き、その後にpackage文を書く
- C. どちらが先でもコンパイルできる
- D. import文は1ファイルに1つしか書けない

<details><summary>答えと解説</summary>

**答え:** A. package文を先に書き、その後にimport文を書く

package文は必ずソースファイルの先頭に記述し、import文はその後に複数記述できます。

</details>

### 問2（通し #25）【穴埋め】

`import` 文を使わずに `jp.ssie.Pack` のようにパッケージ名からクラス名まで全て記述する名称を [ ____ ] という。

<details><summary>答えと解説</summary>

**答え:** 完全修飾名

完全修飾名を使うとimport文なしで他パッケージのクラスを利用でき、同名クラスの衝突も防げます。

</details>

## 6-17. Javaの主なパッケージ（第6回）

> 復習リンク: [📘 単元勉強ノート](../../notes/java-silver/06-17-major-java-packages.md) ｜ [📄 テキスト](../../text/java-silver/06-17-major-java-packages.md)

### 問1（通し #26）【穴埋め】

`String` や `Math` などの基本クラスを含む [ ____ ] パッケージは、`import` 文がなくても使用できる。

<details><summary>答えと解説</summary>

**答え:** java.lang

java.lang は基本パッケージのため、import文を省略してそのまま利用できます。

</details>

### 問2（通し #27）【選択】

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

> 復習リンク: [📘 単元勉強ノート](../../notes/java-silver/06-18-d-option.md) ｜ [📄 テキスト](../../text/java-silver/06-18-d-option.md)

### 問1（通し #28）【穴埋め】

`package jp.ssie;` を宣言した `Sample5_16.java` をカレントディレクトリ配下にパッケージ階層ごと自動生成してコンパイルするコマンドは `javac [ ____ ] . Sample5_16.java` である。

<details><summary>答えと解説</summary>

**答え:** -d

`javac -d . Sample5_16.java` を実行すると、カレントディレクトリ配下に `jp\ssie\Sample5_16.class` が自動生成されます。

</details>

### 問2（通し #29）【選択】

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

> 復習リンク: [📘 単元勉強ノート](../../notes/java-silver/06-19-summary.md) ｜ [📄 テキスト](../../text/java-silver/06-19-summary.md)

### 問1（通し #30）【選択】

実行時に一度だけ呼び出される静的初期化のことを何と呼ぶか？

- A. コンストラクタ
- B. staticイニシャライザ
- C. finalize()メソッド
- D. インスタンス化

<details><summary>答えと解説</summary>

**答え:** B. staticイニシャライザ

staticイニシャライザはクラス読み込み時に一度だけ実行される静的初期化処理です。

</details>

### 問2（通し #31）【穴埋め】

インスタンス化したオブジェクトの初期化を行う [ ____ ] は、クラス名と同じ名前でなければならない。

<details><summary>答えと解説</summary>

**答え:** コンストラクタ

コンストラクタはオブジェクト生成時の初期化を行い、クラス名と同一の名称で定義します。

</details>
