# 6-18. -dオプション

- **教材**: Java Silver 対策講座
- **スライド数**: 3枚

## 要約

`javac` コマンドの `-d` オプションを使って、クラスファイルの出力先を指定すると同時にパッケージ階層に対応するディレクトリを自動生成する方法を学ぶ単元。相対パス・絶対パスの両方が使え、`.`（カレントディレクトリ）を指定する実例（`javac -d . Sample5_16.java`）を確認する。

---

## P1-P3. javacコマンドの -d オプション

```cmd
javac -d [ クラスファイルの生成場所 ] [ コンパイル対象のソースファイル名 ]
```

- クラスファイルの生成場所を相対パスまたは絶対パスで指定すると、パッケージ宣言に応じたディレクトリ階層も自動で作成されます。
- `.` は**カレントディレクトリ**（現在作業を行っているディレクトリ）を表します。

```java
// Sample5_16.java
package jp.ssie;
public class Sample5_16 {
    public static void main(String[] args) {
        System.out.println("-dオプションの使用例");
    }
}
```

```cmd
C:\ocjp>javac -d . Sample5_16.java
```

実行すると、`C:\ocjp\jp\ssie\Sample5_16.class` が自動生成されます。
