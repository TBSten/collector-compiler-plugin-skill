# collector-compiler-plugin-skill

> [!CAUTION]
> このリポジトリは [TBSten/skills に移動](https://github.com/TBSten/skills/blob/main/skills/collector-compiler-plugin.ja.md) しました。

Kotlin Compiler Plugin によるモジュールを超えたオブジェクト収集（コンパイル時 ServiceLoader）の仕組みを、Claude Code の skill として配布するプロジェクト。

## インストール

```sh
npx skills add TBSten/collector-compiler-plugin-skill --skill collector-compiler-plugin
```

## 背景

[metro](https://github.com/ZacSweers/metro) や [koin-compiler-plugin](https://github.com/InsertKoinIO/koin-compiler-plugin) では、Kotlin Compiler Plugin を使って複数モジュールにまたがるアノテーション付きクラスをコンパイル時に収集・集約する仕組みが実装されている。

この仕組みは DI フレームワークに限らず汎用的に有用だが、Compiler Plugin の実装は複雑で参入障壁が高い。本プロジェクトでは、このパターンを Claude Code skill として提供し、ユーザーが自身のプロジェクトに同様の仕組みを容易に導入できるようにすることを目指す。

## 参考リポジトリ

- `references/metro` — ZacSweers/metro: FIR/IR 両フェーズでの contribution 生成・hint 関数による cross-module discovery
- `references/koin-compiler-plugin` — InsertKoinIO/koin-compiler-plugin: hint 関数パッケージによる cross-module definition discovery

## 調査結果の概要

### Cross-Module Discovery の核心

両プロジェクトに共通する「hint 関数パターン」:

```
[Module A のコンパイル]
  1. FIR: @Collectable 付きクラスを検出 → hint 関数スタブ生成
  2. IR: hint 関数の body 生成 → registerFunctionAsMetadataVisible() で公開
  → JAR のメタデータに hint 関数が含まれる

[Module B のコンパイル (Module A に依存)]
  3. referenceFunctions(CallableId) で hint パッケージを検索
  4. hint 関数のパラメータ型から収集対象クラスを復元
```

### 必須 API

| API | 役割 |
|-----|------|
| `CompilerPluginRegistrar` | エントリポイント |
| `FirDeclarationGenerationExtension` | FIR で hint 関数スタブを生成 |
| `IrGenerationExtension` | IR で hint body 生成 + discovery |
| `registerFunctionAsMetadataVisible()` | hint 関数を downstream モジュールに公開 |
| `referenceFunctions(CallableId)` | downstream で hint 関数を検索 |

### metro vs koin の比較

| 観点 | metro | koin |
|------|-------|------|
| hint パッケージ | `metro.hints` | `org.koin.plugin.hints` |
| 関数名 | scope 名由来 (`appScope`) | prefix + metadata (`componentscan_*_single`) |
| メタデータ格納 | パラメータ型のみ | 関数名 + パラメータ名・型 |
| FIR の役割 | nested interface 生成 (DI 固有) | hint 関数スタブ生成 (汎用的) |
| 集約機能 | 除外・置換あり | なし (validation のみ) |
| 核心 API | **同じ** | **同じ** |

### 制約

- **Kotlin 2.3.x+ (K2 compiler) 必須** — K1 では使えないパターン
- Compiler Plugin API は minor version 間で binary compatible ではない

## 汎用 Collector Plugin の設計

### ユーザー向け API

```kotlin
// 収集対象を示す
@Collectable(tag = "api-handler")
class UserApiHandler : ApiHandler { ... }

// 収集結果を取得 (コンパイラが body を生成)
@CollectAll(tag = "api-handler")
fun collectApiHandlers(): List<KClass<*>>
```

### hint 関数フォーマット

- パッケージ: `collector.hints`
- シグネチャ: `fun collect_<tag>(collected: <TargetClass>): Unit`

### モジュール構成

```
annotations/       — @Collectable, @CollectAll (KMP, runtime dependency)
compiler-plugin/   — FIR + IR Extension (JVM, compile-time only)
gradle-plugin/     — Gradle Plugin (compiler plugin の適用)
```

## Skill としての配布

本プロジェクトは Claude Code skill として配布し、ユーザーのプロジェクトに上記構成の scaffold を対話的に生成する。

1. ヒアリング — プロジェクト構成・収集要件を確認
2. 設計確認 — アノテーション名・パッケージ名を決定
3. コード生成 — 全ファイルの scaffold を生成
4. 動作確認ガイド — ビルド・テスト方法を案内
