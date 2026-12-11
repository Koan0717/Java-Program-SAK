# 📘 Java Silver 対策講座 / 6-17. Javaの主なパッケージ 勉強ノート

> [📄 完全テキスト](../../text/java-silver/06-17-major-java-packages.md) ｜ [📝 確認問題](../../quiz/java-silver-quiz.md) ｜ [第6回まとめ](../by-lesson/lesson-06.md)

## ✅ 学習成果チェックリスト（シラバス）

- [ ] コンストラクタ、インスタンス化の説明ができること。
- [ ] パッケージとアクセス修飾子の関係を説明できること。
- [ ] ガベージコレクションについて説明できること。
- [ ] 必要なクラスをimportできること。

## 📌 単元要約

Javaがクラスライブラリとして標準提供している代表的な6つのパッケージ（java.lang, java.awt, javax.swing, java.io, java.net, java.util）の役割と主なクラスを一覧で学ぶ単元。特に `java.lang` パッケージは基本パッケージのため `import` 文なしで利用できる点が重要。

## 📝 要点サマリー

- `java.lang` は基本パッケージであり、`import` 文を記述しなくても `String`, `Math`, `Integer` 等を使用できる
- `java.util` には `ArrayList`, `HashSet`, `Vector` などのコレクションフレームワークやユーティリティクラスが含まれる
- `java.io` はファイルやデータストリームの入出力、`java.net` はネットワーク、`java.awt` / `javax.swing` はGUIコンポーネントを提供する

## 💻 重要コマンド・コード例

（コード例なし）

## 📖 重要用語の解説

| 用語 | 意味・解説 |
|---|---|
| java.lang | Javaの基本クラス（String, Math, Integer等）を提供するパッケージ。import文なしで使用可能。 |
| java.util | コレクション（ArrayList, HashSet等）やユーティリティクラスを提供するパッケージ。 |
| java.io | データストリーム、直列化、ファイル入出力（File, PrintWriter, BufferedWriter等）を提供するパッケージ。 |
| java.net | ネットワークアプリケーション用クラス（Socket, ServerSocket, URL等）を提供するパッケージ。 |

## ✍️ 自分のメモ

> ここに分からなかった点・覚えたいことを書く
