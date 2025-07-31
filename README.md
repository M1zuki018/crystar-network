# CryStar Network

Unity向けGoogle Sheetsデータ連携パッケージです。
ゲーム開発における外部データ管理を簡単かつ効率的に行えます。

## 特徴

- **非同期データ読み取り**: UniTaskを使用した非同期処理
- **設定ウィザード**: GUI付きセットアップウィザードで導入
- **エディタ統合**: Unity Editor上での設定・テスト・デバッグ機能
- **シングルトン管理**: DontDestroyOnLoadによる安全なインスタンス管理

## インストール

### Package Managerから（推奨）

1. Unity Package Managerを開く
2. `+` → `Add package from git URL...`
3. 以下のURLを入力：

```
https://github.com/M1zuki018/crystar-network.git
```

### 特定のバージョンをインストール

```
https://github.com/M1zuki018/crystar-network#v1.0.0.git
```

### 手動インストール

`Packages/manifest.json`に以下を追加：

```json
{
  "dependencies": {
    "com.crystar.network": "https://github.com/M1zuki018/crystar-network.git"
  }
}
```

## ⚡ クイックスタート

### 1. セットアップウィザードの実行

```
CryStar > Network > Setup Wizard
```

ウィザードに従って以下を設定：
- Google Cloud Console プロジェクト作成
- Google Sheets API有効化
- サービスアカウント作成
- 認証キーファイル配置

### 2. スプレッドシート設定

```csharp
// スプレッドシートを登録
var service = SheetsDataService.Instance;
service.AddSpreadsheetConfig("PlayerData", "your-spreadsheet-id", "プレイヤーデータ管理用");
```

### 3. データ読み取り

```csharp
// 非同期でデータを取得
var data = await SheetsDataService.Instance
    .ReadFromSpreadsheetAsync("PlayerData", "Sheet1!A1:C10");

foreach (var row in data)
{
    Debug.Log($"Row: {string.Join(", ", row)}");
}
```

## 📖 使用例

### ゲームアイテムデータの管理

```csharp
public class ItemDataManager : MonoBehaviour
{
    [System.Serializable]
    public class ItemData
    {
        public int id;
        public string name;
        public int price;
        public string description;
    }

    private async void Start()
    {
        var items = await LoadItemDataAsync();
        foreach (var item in items)
        {
            Debug.Log($"Item: {item.name} - {item.price}G");
        }
    }

    private async UniTask<List<ItemData>> LoadItemDataAsync()
    {
        var data = await SheetsDataService.Instance
            .ReadFromSpreadsheetAsync("GameData", "Items!A2:D100");

        var items = new List<ItemData>();
        foreach (var row in data)
        {
            if (row.Count >= 4)
            {
                items.Add(new ItemData
                {
                    id = int.Parse(row[0].ToString()),
                    name = row[1].ToString(),
                    price = int.Parse(row[2].ToString()),
                    description = row[3].ToString()
                });
            }
        }
        return items;
    }
}
```

### 多言語対応

```csharp
public class LocalizationManager : MonoBehaviour
{
    private Dictionary<string, Dictionary<string, string>> _localizedTexts;

    private async void Start()
    {
        await LoadLocalizationAsync();
    }

    private async UniTask LoadLocalizationAsync()
    {
        var data = await SheetsDataService.Instance
            .ReadFromSpreadsheetAsync("Localization", "Texts!A1:D100");

        _localizedTexts = new Dictionary<string, Dictionary<string, string>>();
        
        // ヘッダー行から言語を取得
        var languages = data[0].Skip(1).Select(x => x.ToString()).ToArray();
        
        foreach (var language in languages)
        {
            _localizedTexts[language] = new Dictionary<string, string>();
        }

        // データ行を処理
        for (int i = 1; i < data.Count; i++)
        {
            var row = data[i];
            var key = row[0].ToString();
            
            for (int j = 1; j < row.Count && j <= languages.Length; j++)
            {
                var language = languages[j - 1];
                var text = row[j].ToString();
                _localizedTexts[language][key] = text;
            }
        }
    }

    public string GetText(string key, string language = "ja")
    {
        return _localizedTexts.TryGetValue(language, out var texts) && 
               texts.TryGetValue(key, out var text) ? text : key;
    }
}
```

## エラーハンドリング

```csharp
try
{
    var data = await SheetsDataService.Instance
        .ReadFromSpreadsheetAsync("GameData", "Items!A1:D10");
}
catch (FileNotFoundException e)
{
    Debug.LogError("認証キーファイルが見つかりません: " + e.Message);
}
catch (UnauthorizedAccessException e)
{
    Debug.LogError("スプレッドシートへのアクセス権限がありません: " + e.Message);
}
catch (Exception e)
{
    Debug.LogError("データ取得エラー: " + e.Message);
}
```

## 設定

### GoogleApiSettingsSO

```csharp
[CreateAssetMenu(fileName = "GoogleApiSettings", menuName = "CryStar/Network/Google API Settings")]
public class GoogleApiSettingsSO : ScriptableObject
{
    public string ServiceAccountKeyFileName = "service-account-key.json";
    public string ApplicationName = "My Unity Game";
}
```

### SpreadsheetConfig

```csharp
[System.Serializable]
public class SpreadsheetConfig
{
    public string Name;           // 識別名
    public string SpreadsheetId;  // Google SheetsのID
    public string Description;    // 説明（任意）
}
```


## 要件

- **Unity 2022.3** 以上
- **UniTask** (自動でインストールされます)

### External Dependencies (NuGet)
以下のライブラリが必要です。
https://www.nuget.org/　などから、 手動でインストールする必要があります：

- **Google.Apis** (1.68.0)
- **Google.Apis.Auth** (1.68.0)
- **Google.Apis.Core** (1.68.0)
- **Google.Apis.Drive.v3**（1.69.0.3783）
- **Google.Apis.Sheets.v4** (1.68.0.3005)
- **Newtonsoft.Json** (13.0.3)

## セキュリティ

- サービスアカウント認証
- 読み取り専用スコープ
- StreamingAssetsでの安全なキー管理
- 本番ビルド時の自動キー除外

## ライセンス

MIT License

## 変更履歴

詳細な変更履歴は[CHANGELOG.md](CHANGELOG.md)をご覧ください。
