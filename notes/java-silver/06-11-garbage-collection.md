# 📘 Java Silver 対策講座 / 6-11. ガベージコレクション 勉強ノート

> [📄 完全テキスト](../../text/java-silver/06-11-garbage-collection.md) ｜ [📝 確認問題](../../quiz/java-silver-quiz.md) ｜ [第6回まとめ](../by-lesson/lesson-06.md)

## ✅ 学習成果チェックリスト（シラバス）

- [ ] コンストラクタ、インスタンス化の説明ができること。
- [ ] パッケージとアクセス修飾子の関係を説明できること。
- [ ] ガベージコレクションについて説明できること。
- [ ] 必要なクラスをimportできること。

## 📌 単元要約

JVM（Java仮想マシン）が不要になったオブジェクトのメモリを自動解放する「ガベージコレクション」と、それを実行する「ガベージコレクタ」の仕組みを学ぶ単元です。基本データ型と参照型のメモリ管理の違い、参照が切れたオブジェクトがGC対象になる流れ、および `System.gc()` や `Runtime.getRuntime().gc()` で実行を促す方法（ただし実行タイミングの強制制御は不可）を確認します。

## 📝 要点サマリー

- Javaのメモリ管理はJVMが行い、どこからも参照されていないオブジェクトを解放する機能をガベージコレクションという
- 参照変数に `null` を代入したり別の参照先に切り替えたりすると、元のオブジェクトへの参照が切れてGCの対象になる
- 参照が切れただけではメモリは即座に解放されず、ガベージコレクションが実行されて初めて解放される
- ガベージコレクタの実行タイミングはプログラマが強制制御できない
- `System.gc()` または `Runtime.getRuntime().gc()` でガベージコレクタの実行を「促す」ことができる（`Runtime` は `new` 不可）

## 💻 重要コマンド・コード例

**ページ1（第5章 クラス定義 ガベージコレクション）**

```
String str = new String("こんにちは");
str = null;
String name = new String("鈴木");
```

**ページ3（第5章 クラス定義 ガベージコレクション）**

```
int num = 5;
num = 10;
```

**ページ4（第5章 クラス定義 ガベージコレクション）**

```
String str1 = "こんにちは";
str1 = "Hello!!";
```

**ページ5（第5章 クラス定義 ガベージコレクション）**

```
System.gc();
```

**ページ5（第5章 クラス定義 ガベージコレクション）**

```
Runtime rt = Runtime.getRuntime();
rt.gc();
rt.totalMemory(); // JVM（Java仮想マシン）に割り当てられた合計メモリ容量を戻す
rt.freeMemory(); // JVMの空きメモリ容量を戻す
```

**ページ6（第5章 クラス定義 ガベージコレクション）**

```
public class Sample5_10 {
    public static void main(String[] args) {
        // ↓newによるインスタンス化はできない
        // Runtime rt = new Runtime();
        Runtime rt = Runtime.getRuntime();
        System.out.println("JVM free memory before running gc:" + rt.freeMemory());
        rt.gc();
        System.out.println("JVM free memory after running gc :" + rt.freeMemory());
    }
}
```

## 📖 重要用語の解説

| 用語 | 意味・解説 |
|---|---|
| ガベージコレクション（GC） | プログラム中でどこからも参照されていないオブジェクトを探し、JVMが自動的にメモリを解放する機能。 |
| ガベージコレクタ | 使われなくなったオブジェクトをメモリから解放する実行主体。実行タイミングの強制制御はできない。 |
| System.gc() | ガベージコレクタの実行を促すためのメソッド。 |
| Runtime.getRuntime() | newでインスタンス化できない Runtime クラスのインスタンスを取得するstaticメソッド。`gc()`, `totalMemory()`, `freeMemory()` 等を利用できる。 |

## ✍️ 自分のメモ

> ここに分からなかった点・覚えたいことを書く
