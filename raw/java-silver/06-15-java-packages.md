# 6-15. Javaパッケージ

- **教材**: Java Silver 対策講座
- **スライド数**: 5枚

## 要約

クラス名の衝突を防ぐJavaの「パッケージ」と `package` 文の記述ルール、およびパッケージ化されたクラスのコンパイルと実行手順を学ぶ単元。`package` 文はソースファイルの先頭（空白行・コメントの直後可）に記述し、コンパイル時はディレクトリ区切り（`\`）、実行時はピリオド区切り（`.`）でパッケージ階層の最上層が見える場所から指定することを解説する。

---

## P1. Javaパッケージとpackage文

クラス名の衝突を防ぐために別々のパッケージにまとめることを**パッケージ化**といいます。`package` 文はソースファイルの先頭（空白行・コメントは前可）に記述し、スコープはソースファイル全体になります。記述しない場合は**無名パッケージ**に属します。

```java
package パッケージ名;
class クラス名 {・・・}
```

## P2-P5. パッケージ化の利用例とコンパイル・実行手順（Sample5_13.java）

```java
package jp.ssie;

class Staff {
    void print() {
        System.out.println("パッケージサンプル");
    }
}

class Sample5_13 {
    public static void main(String[] args) {
        Staff s1 = new Staff();
        s1.print();
    }
}
```

### コンパイルと実行の流れ
1. パッケージ名に応じたディレクトリ（`C:\ocjp\jp\ssie`）を作成する。
2. 最下層（`ssie`）にソースファイル（`Sample5_13.java`）を保存する。
3. 最上層が見える場所（`C:\ocjp`）から `\` 区切りでコンパイルする：
   ```cmd
   C:\ocjp>javac jp\ssie\Sample5_13.java
   ```
4. 最下層にクラスファイル（`Sample5_13.class`, `Staff.class`）が生成される。
5. 最上層が見える場所（`C:\ocjp`）から `.` 区切りで実行する：
   ```cmd
   C:\ocjp>java jp.ssie.Sample5_13
   パッケージサンプル
   ```
