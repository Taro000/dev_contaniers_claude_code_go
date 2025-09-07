# CLAUDE.md

このファイルは、このリポジトリでコードを扱う際のClaude Code (claude.ai/code) へのガイダンスを提供します。

## 開発コマンド

**ビルドと実行**:
- `go build`
- `go run`
- `go mod tidy` - 依存関係を管理（現在は外部依存関係なし）

**開発環境**:
- Go 1.21.13を使用したDevContainers
- `/workspaces/dev_con_claude`での開発
- Claude Codeの権限は`.claude/settings.json`で設定

## プロジェクト アーキテクチャ

これは以下の構造を持つ最小限のGoアプリケーションです：
- **エントリーポイント**: `main.go` - シンプルなHello Worldアプリケーション

## DevContainerセットアップ

プロジェクトではカスタムDevContainer設定を使用：
- **ベースイメージ**: Go 1.21 bullseye (Microsoftのgolangイメージ)
- **機能**: Node.jsサポート + Claude Code統合
- **Claude権限**: goコマンド、treeコマンドを許可

## 開発ノート

- **現在の状態**: 単一のmain.goファイルを持つ最小限のスタータープロジェクト
- **テストフレームワーク**: まだテストファイルは存在しない
- **外部依存関係**: Go標準ライブラリのみ使用
- **シンプルなビルドプロセス**: 手動の`go build`コマンド、ビルド自動化なし

## Gitリポジトリ

- **メインブランチ**: `main`
- **最近の活動**: DevContainer設定の変更
- 追加のGoパッケージ、テスト、ビルド自動化での拡張準備完了