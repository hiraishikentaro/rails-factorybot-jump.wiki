# Rails FactoryBot Jump

**🔗 言語切り替え**: [English](https://github.com/hiraishikentaro/rails-factorybot-jump/wiki/Home) | [日本語](#rails-factorybot-jump)

## 技術概要

Rails FactoryBot Jump は、Rails テストファイルから FactoryBot ファクトリーやトレイト定義へのインテリジェントなナビゲーションを提供する VSCode 拡張です。拡張機能がテストファイル内のファクトリー呼び出しを検出し、対応するファクトリーやトレイト定義へ直接ジャンプできるクリック可能なリンクを作成します。

**コア技術**: リアルタイムファイル監視とインテリジェントキャッシングを備えた TypeScript ベースの VSCode 拡張

## 主要機能

- **スマート検出**: FactoryBot ファクトリー呼び出し（`create(:user)`、`build(:post)` など）を自動検出
- **トレイトサポート**: ファクトリー定義内の特定のトレイトへのナビゲーション
- **リアルタイム更新**: ファクトリーファイル変更時の自動キャッシュ更新
- **設定可能なパス**: カスタムファクトリーディレクトリ構造のサポート
- **クロスプラットフォーム**: Windows、macOS、Linux で動作
- **包括的なテストスイート**: ユニットテストと統合テストの完全対応
- **エラー通知システム**: ユーザーエクスペリエンス向上のためのエラーハンドリング
- **パフォーマンス最適化**: 改良されたキャッシュ管理とファクトリー解析ロジック

## クイックナビゲーション

### 🚀 はじめに

- [開発環境セットアップ](https://github.com/hiraishikentaro/rails-factorybot-jump/wiki/JA-Getting-Started-Development-Setup) - 開発環境の構築
- [クイックスタート](https://github.com/hiraishikentaro/rails-factorybot-jump/wiki/JA-Getting-Started-Quick-Start) - 5 分で始める
- [アーキテクチャ概要](https://github.com/hiraishikentaro/rails-factorybot-jump/wiki/JA-Getting-Started-Architecture-Overview) - 高レベルシステム設計
- [コア概念](https://github.com/hiraishikentaro/rails-factorybot-jump/wiki/JA-Getting-Started-Core-Concepts) - 重要な概念

### 🏗️ アーキテクチャ

- [技術スタック](https://github.com/hiraishikentaro/rails-factorybot-jump/wiki/JA-Architecture-Technology-Stack) - 言語、フレームワーク、ツール
- [システム設計](https://github.com/hiraishikentaro/rails-factorybot-jump/wiki/JA-Architecture-System-Design) - 全体的なアーキテクチャパターン
- [モジュール構造](https://github.com/hiraishikentaro/rails-factorybot-jump/wiki/JA-Architecture-Module-Structure) - コード構成
- [データフロー](https://github.com/hiraishikentaro/rails-factorybot-jump/wiki/JA-Architecture-Data-Flow) - システム内でのデータの流れ

### 🧪 テスト

- [テスト戦略](https://github.com/hiraishikentaro/rails-factorybot-jump/wiki/JA-Testing-Testing-Strategy) - 全体的なテストアプローチ
- [ユニットテスト](https://github.com/hiraishikentaro/rails-factorybot-jump/wiki/JA-Testing-Unit-Testing) - ユニットテストの書き方と実行方法

### 📚 開発ガイド

- [ローカル開発](https://github.com/hiraishikentaro/rails-factorybot-jump/wiki/JA-Development-Guides-Local-Development) - ローカルでの実行
- [デバッグ](https://github.com/hiraishikentaro/rails-factorybot-jump/wiki/JA-Development-Guides-Debugging) - デバッグ技術
- [コードスタイル](https://github.com/hiraishikentaro/rails-factorybot-jump/wiki/JA-Development-Guides-Code-Styles) - コーディング規約

### 🚀 デプロイ

- [ビルドプロセス](https://github.com/hiraishikentaro/rails-factorybot-jump/wiki/JA-Deployment-Build-Process) - プロジェクトのビルド方法
- [設定](https://github.com/hiraishikentaro/rails-factorybot-jump/wiki/JA-Deployment-Configuration) - 環境設定

## 技術文書

### API リファレンス

- [VSCode Extension API](https://code.visualstudio.com/api) - 公式 VSCode 拡張ドキュメント
- [FactoryBot ドキュメント](https://github.com/thoughtbot/factory_bot) - 公式 FactoryBot ドキュメント

### 主要な開発者リソース

- **リポジトリ**: [rails-factorybot-jump](https://github.com/hiraishikentaro/rails-factorybot-jump)
- **CI/CD**: [GitHub Actions](https://github.com/hiraishikentaro/rails-factorybot-jump/actions)
- **パッケージレジストリ**: [VSCode Marketplace](https://marketplace.visualstudio.com/items?itemName=hir4ken.rails-factorybot-jump)
- **課題**: [GitHub Issues](https://github.com/hiraishikentaro/rails-factorybot-jump/issues)

## 現在のバージョン

**バージョン**: 1.3.0

**言語**: TypeScript

**ライセンス**: MIT
