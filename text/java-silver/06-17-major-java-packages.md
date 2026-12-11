# Java Silver 対策講座 / 6-17. Javaの主なパッケージ

- **教科書**: Java Silver 対策講座
- **シラバス区分**: JavaSilver対策講座
- **対応回次**: 第6回
- **ページ数**: 1 ページ
- **取得日時**: 2026-12-10T07:14:45.533Z
- **URL**: https://app.bookns.jp/
- **学習リンク**: [📘 単元勉強ノート](../../notes/java-silver/06-17-major-java-packages.md) ｜ [📝 確認問題](../../quiz/java-silver-quiz.md)

## 📌 単元の概要

Javaがクラスライブラリとして標準提供している代表的な6つのパッケージ（java.lang, java.awt, javax.swing, java.io, java.net, java.util）の役割と主なクラスを一覧で学ぶ単元。特に `java.lang` パッケージは基本パッケージのため `import` 文なしで利用できる点が重要。

---

## 6-17. Javaの主なパッケージ

### ページ 1：第5章 クラス定義 - Javaの主なパッケージ

■ Javaの主なパッケージ
Javaでは、開発者が頻繁に使用する機能などを纏めたクラスをパッケージ化して、クラスライブラリという形で提供しています。主なパッケージを以下の表5-2に示します。なお、クラスライブラリの詳細につきましては、https://docs.oracle.com/javase/jp/8/docs/api/ をご参照ください。
なお、java.langパッケージは、基本パッケージですのでimport文がなくても使用できます。

【表5-2 主なパッケージ】
・java.lang：Java言語の設計にあたり基本的なクラスを提供します。（主なクラス：Stringクラス、Mathクラス、Integerクラス）
・java.awt：ユーザインタフェースの作成およびグラフィックスとイメージのペイント用のすべてのクラスを含みます。（主なクラス：Buttonクラス、Canvasクラス、Checkboxクラス）
・javax.swing：すべてのプラットフォームで可能な限り同じように機能する、「軽量」（Java共通言語）コンポーネントのセットを提供します。（主なクラス：JButtonクラス、JTreeクラス、JTableクラス）
・java.io：データストリーム、直列化、およびファイルシステムを介したシステム入出力について規定します。（主なクラス：Fileクラス、PrintWriterクラス、BufferedWriterクラス）
・java.net：ネットワークアプリケーションの実装のためのクラスを提供します。（主なクラス：Socketクラス、ServerSocketクラス、URLクラス）
・java.util：コレクションフレームワーク、レガシーコレクションクラス、イベントモデル、日時機能、国際化、およびさまざまなユーティリティクラス(String Tokenizer、乱数ジェネレーター、およびビット配列)が含まれています。（主なクラス：HashSetクラス、ArrayListクラス、Vectorクラス）

