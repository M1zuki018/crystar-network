# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [1.0.0] - 2025-08-01

### Added
- **SheetsDataService**: Google Sheets API v4を使用した非同期データ読み取りサービス
- **GoogleApiSettingsSO**: Google API認証設定を管理するScriptableObject
- **SpreadsheetConfig**: スプレッドシート接続設定のデータクラス
- **SheetsServiceSetupWizard**: GUI付きセットアップウィザード
- **SheetsDataServiceEditor**: Inspector拡張によるデバッグ・テスト機能
- **GoogleApiSettingsSOEditor**: 設定アセットの作成・管理ツール

### Features
- **非同期データ処理**: UniTaskベースの非同期読み取り
- **インテリジェントキャッシュ**: メモリ効率の良いデータキャッシュシステム
- **シングルトン管理**: DontDestroyOnLoadによる安全なインスタンス管理
- **エラーハンドリング**: 堅牢なエラー処理とリトライ機能
- **リアルタイム更新**: 強制リフレッシュとキャッシュクリア機能

### Editor Tools
- **セットアップウィザード**: ステップバイステップの導入ガイド
- **接続テスト**: Google Sheets APIの接続確認機能
- **デバッグツール**: キャッシュ統計とデータ内容の確認
- **設定管理**: スプレッドシート設定の動的追加・削除

### Security
- **サービスアカウント認証**: OAuth2.0サービスアカウントによる安全な認証
- **読み取り専用スコープ**: 最小権限の原則に基づくアクセス制御
- **StreamingAssets管理**: 認証キーファイルの適切な配置と管理

### Performance
- **キャッシュシステム**: 同一データの重複取得を防止

### Dependencies
- Unity 2022.3以上
- UniTask 2.3.3以上
- Google.Apis.Sheets.v4 (自動解決)
- Google.Apis.Auth (自動解決)

### Quality Assurance
- 包括的なエラーハンドリング
- メモリリーク防止機能
- スレッドセーフな実装
- 例外処理とログ出力の最適化