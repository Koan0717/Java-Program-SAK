# 6-17. Javaの主なパッケージ

- **教材**: Java Silver 対策講座
- **スライド数**: 1枚

## 要約

Javaがクラスライブラリとして標準提供している代表的な6つのパッケージ（java.lang, java.awt, javax.swing, java.io, java.net, java.util）の役割と主なクラスを一覧で学ぶ単元。特に `java.lang` パッケージは基本パッケージのため `import` 文なしで利用できる点が重要。

---

## P1. Javaの主なパッケージ（表5-2）

`java.lang` パッケージは基本パッケージのため、**`import` 文がなくても使用できます**。

| パッケージ | 説明 | 主なクラス |
| --- | --- | --- |
| `java.lang` | Java言語の設計にあたり基本的なクラスを提供 | `String`, `Math`, `Integer` |
| `java.awt` | UIの作成・グラフィックスとイメージのペイント用クラス | `Button`, `Canvas`, `Checkbox` |
| `javax.swing` | プラットフォーム共通の「軽量」GUIコンポーネント | `JButton`, `JTree`, `JTable` |
| `java.io` | データストリーム、直列化、ファイルシステム入出力 | `File`, `PrintWriter`, `BufferedWriter` |
| `java.net` | ネットワークアプリケーション実装用クラス | `Socket`, `ServerSocket`, `URL` |
| `java.util` | コレクションフレームワーク、日時、国際化、ユーティリティ | `HashSet`, `ArrayList`, `Vector` |
