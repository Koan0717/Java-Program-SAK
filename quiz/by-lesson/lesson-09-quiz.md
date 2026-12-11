# 📝 第9回：[Java Silver] 例外処理 ラムダ式 確認問題

> [📚 総合目次](../../README.md) ｜ [📗 第9回 まとめノート](../../notes/by-lesson/lesson-09.md)
- 収録単元: 2 単元 ／ 問題数: **10 問**
- 答えと解説は `<details>` をクリックすると開きます。

## 8. 例外処理（第9回）

> 復習リンク: [📘 単元勉強ノート](../../notes/java-silver/08-exception-handling.md) ｜ [📄 テキスト](../../text/java-silver/08-exception-handling.md)

### 問1（通し #1）【選択】

次の例外クラスのうち、コンパイル時に例外処理（try-catch または throws）が必須である「チェックされる例外（checked例外）」はどれか？

- A. NullPointerException
- B. ArithmeticException
- C. IOException
- D. StackOverflowError

<details><summary>答えと解説</summary>

**答え:** C. IOException

IOExceptionはRuntimeException以外のExceptionのサブクラスであり、checked例外です。A・BはRuntimeException系、DはError系のためunchecked例外です。

</details>

### 問2（通し #2）【選択】

複数のcatchブロックを記述する際、継承関係にある例外クラス（例：ArrayIndexOutOfBoundsException と IndexOutOfBoundsException）の正しい記述順はどれか？

- A. スーパークラスを先に、サブクラスを後に記述する
- B. サブクラスを先に、スーパークラスを後に記述する
- C. どちらの順番でもコンパイルできる
- D. 継承関係のある例外は複数catchに記述できない

<details><summary>答えと解説</summary>

**答え:** B. サブクラスを先に、スーパークラスを後に記述する

catchは上から順に評価されるため、スーパークラスを先に書くとサブクラスのcatchに到達できずコンパイルエラーになります。

</details>

### 問3（通し #3）【穴埋め】

try-catch-finally構造において、finallyブロックの実行前に [ ____ ] メソッドが呼び出された場合は、finallyブロックは実行されない。

<details><summary>答えと解説</summary>

**答え:** System.exit()

System.exit()はJVM自体を終了させるため、後続のfinallyブロックは実行されません。

</details>

### 問4（通し #4）【選択】

スーパークラスのメソッド `public void someMethod() throws IOException` をサブクラスでオーバーライドするとき、コンパイルエラーになる宣言はどれか？

- A. public void someMethod() {}
- B. public void someMethod() throws FileNotFoundException {}
- C. public void someMethod() throws RuntimeException {}
- D. public void someMethod() throws Exception {}

<details><summary>答えと解説</summary>

**答え:** D. public void someMethod() throws Exception {}

オーバーライド時は親メソッドの例外（IOException）と同じかサブクラス（FileNotFoundException）、throws省略、またはRuntimeException系のみ許可されます。スーパークラスであるExceptionはNGです。

</details>

### 問5（通し #5）【記述】

マルチキャッチで `catch (FileNotFoundException | IOException e)` と記述するとコンパイルエラーになる理由を簡潔に述べよ。

<details><summary>答えと解説</summary>

**答え:** FileNotFoundExceptionとIOExceptionは継承関係にあるため、マルチキャッチで列記できないから。

マルチキャッチ（`|` 区切り）では、継承関係にある例外クラスを並べて記述することは禁止されています。

</details>

## 9. ラムダ式（第9回）

> 復習リンク: [📘 単元勉強ノート](../../notes/java-silver/09-lambda-expressions.md) ｜ [📄 テキスト](../../text/java-silver/09-lambda-expressions.md)

### 問1（通し #6）【選択】

関数型インタフェースの定義として正しいものはどれか？

- A. メソッドを1つだけ持つインタフェース（default/staticメソッドも不可）
- B. 抽象メソッドが1つだけ定義されているインタフェース（default/staticメソッドは複数可）
- C. abstractクラスを継承したインタフェース
- D. 引数が1つだけのメソッドを持つインタフェース

<details><summary>答えと解説</summary>

**答え:** B. 抽象メソッドが1つだけ定義されているインタフェース（default/staticメソッドは複数可）

関数型インタフェースは抽象メソッドが1つだけのインタフェースです。defaultメソッドやstaticメソッド、Objectクラスのpublicメソッドは含まれていても構いません。

</details>

### 問2（通し #7）【選択】

次のラムダ式の記述のうち、コンパイルエラーになるものはどれか？

- A. Predicate<String> p = (String t) -> { return t.equals("Hello"); };
- B. Predicate<String> p = (t) -> t.equals("Hello");
- C. Predicate<String> p = t -> t.equals("Hello");
- D. Predicate<String> p = String t -> t.equals("Hello");

<details><summary>答えと解説</summary>

**答え:** D. Predicate<String> p = String t -> t.equals("Hello");

引数の `()` を省略できるのは引数が1つだけのときで、その場合は引数の型名も必ず省略する必要があります。

</details>

### 問3（通し #8）【穴埋め】

ラムダ式の処理内容がreturn文1行だけの場合、中括弧 `{}` と [ ____ ] キーワードは必ず両方同時に省略する必要がある。

<details><summary>答えと解説</summary>

**答え:** return

`{}` だけ、または `return` だけの片方省略はコンパイルエラーになります。

</details>

### 問4（通し #9）【選択】

メソッド内に定義するローカルクラスから、そのメソッド内のローカル変数 `y` にアクセスする場合のルールとして正しいものはどれか（JDK 8以降）？

- A. どんなローカル変数でも自由に参照・変更できる
- B. final指定されているか、値が変更されない（事実上final）変数であれば参照できる
- C. static修飾子が付いたローカル変数のみ参照できる
- D. ローカル変数には一切アクセスできない

<details><summary>答えと解説</summary>

**答え:** B. final指定されているか、値が変更されない（事実上final）変数であれば参照できる

JDK 8以降はfinal指定がなくても値が変更されなければ事実上finalとみなされてアクセスできますが、値を変更するとコンパイルエラーになります。

</details>

### 問5（通し #10）【記述】

匿名クラスとラムダ式で、`Predicate<String>` の `test` メソッドを「引数が "Hello" と等しいか判定する」処理として最も短いラムダ式で記述せよ。

<details><summary>答えと解説</summary>

**答え:** Predicate<String> pre = t -> t.equals("Hello");

引数が1つなので型名と `()` を省略し、処理がreturn文1行なので `{}` と `return` を同時に省略して `t -> t.equals("Hello")` と書けます。

</details>
