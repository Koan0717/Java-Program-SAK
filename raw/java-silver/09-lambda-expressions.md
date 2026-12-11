# 9. ラムダ式

- 講座: Java Silver 対策講座（第9回）
- スライド数: 20枚

## 要約

Java 8で導入されたラムダ式を理解するための前提知識として、ネストクラス（非static/static）、ローカルクラス、匿名クラス、関数型インタフェース（`Predicate`/`Consumer`/`Supplier`等）を順に学ぶ単元です。さらに、ラムダ式の基本構文とJava Silver試験で頻出の省略記法ルール（型名省略・`()`省略・`{}`と`return`の同時省略）を正確に押さえます。

---

## 9-1〜9-4. ネストクラス・ローカルクラス・匿名クラス
- **非staticネストクラス**: 外部クラスのインスタンス経由で `MyTopLevel.MyInner inner = mt.new MyInner();` で生成。外部クラスの `private` メンバにアクセス可能。
- **staticネストクラス**: `new MyTopLevelS.StaticNested()` で直接生成可能。
- **ローカルクラス**: メソッド内に定義。アクセス修飾子・`static`不可。`final`または事実上`final`（JDK 8以降）なローカル変数・引数にアクセス可能。
- **匿名クラス**: 名前を持たないネストクラス。`new クラス名/インタフェース名() { ... }` で定義と同時にインスタンス化。

## 9-5〜9-7. 関数型インタフェース・ラムダ式・省略記法
- **関数型インタフェース**: 抽象メソッドが1つだけのインタフェース（`default`/`static`メソッドは複数可）。
  - `Predicate<T>` (`boolean test(T t)`), `Consumer<T>`, `Supplier<T>`
- **ラムダ式の省略記法**:
  - 引数の型名省略：省略する場合は全引数の型名を省略する（`(int a, b) -> ...` はエラー）。
  - `{}` と `return`：return文1行のみのときは両方同時に省略する（片方だけ省略はエラー）。
  - `()` 省略：引数が1つだけのとき省略可、ただし型名も必ず省略する（`int a -> ...` や `a, b -> ...` はエラー）。

```java
// 基本形
Predicate<String> pre1 = (String t) -> { return t.equals("Hello"); };
// 省略形
Predicate<String> pre2 = t -> t.equals("Hello");
```
