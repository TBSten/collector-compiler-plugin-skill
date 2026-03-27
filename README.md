# collector-compiler-plugin-skill

Kotlin Compiler Plugin によるモジュールを超えたオブジェクト収集（コンパイル時 ServiceLoader）の仕組みを、Claude Code の skill として配布するプロジェクト。

## 背景

[metro](https://github.com/ZacSweers/metro) や [koin-compiler-plugin](https://github.com/InsertKoinIO/koin-compiler-plugin) では、Kotlin Compiler Plugin を使って複数モジュールにまたがるアノテーション付きクラスをコンパイル時に収集・集約する仕組みが実装されている。

この仕組みは DI フレームワークに限らず汎用的に有用だが、Compiler Plugin の実装は複雑で参入障壁が高い。本プロジェクトでは、このパターンを Claude Code skill として提供し、ユーザーが自身のプロジェクトに同様の仕組みを容易に導入できるようにすることを目指す。

## 参考リポジトリ

- `references/metro` — ZacSweers/metro: FIR/IR 両フェーズでの contribution 生成・hint 関数による cross-module discovery
- `references/koin-compiler-plugin` — InsertKoinIO/koin-compiler-plugin: hint 関数パッケージによる cross-module definition discovery

## 仕組みの概要

両プロジェクトに共通するパターン:

1. **マーカーアノテーション** — 収集対象のクラスにアノテーションを付与
2. **FIR フェーズ** — アノテーション検出、hint 関数のスタブ生成
3. **IR フェーズ** — hint 関数の実体生成、cross-module discovery、集約
4. **hint 関数** — 合成パッケージに関数を生成し、パラメータ型として収集対象クラスを参照可能にすることで、モジュール境界を超えた discovery を実現
