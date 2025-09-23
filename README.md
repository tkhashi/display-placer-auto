# display-placer-auto

macOS用のディスプレイ構成を簡単に切り替えるCLIツールです。

## 概要

MacBook + 外部ディスプレイ環境で、以下の切り替えをワンコマンドで実行できます：

- **Mirror Mode**: 外部ディスプレイを主ディスプレイにしてミラーリング
- **Restore Mode**: 元の拡張構成に復元（MacBook主、外部拡張）

## 特徴

✅ **ワンコマンド切り替え**: `mirror`/`restore`の2コマンドのみ  
✅ **動的ディスプレイ検出**: ディスプレイID変更に自動対応  
✅ **フォールバック機能**: 失敗時の安全な復旧  
✅ **シンプルインストール**: 単一ファイル、設定不要  
✅ **詳細ログ出力**: カラフルで分かりやすい進行状況表示  

## 必要条件

- **macOS** 10.14+ (Mojave以降)
- **displayplacer** (Homebrew経由でインストール)

```bash
brew install displayplacer
```

## インストール

### 方法1: 直接ダウンロード
```bash
# スクリプトをダウンロード
curl -O https://raw.githubusercontent.com/[username]/display-placer-auto/main/display-placer-auto

# 実行権限付与
chmod +x display-placer-auto
```

### 方法2: Git clone
```bash
git clone https://github.com/[username]/display-placer-auto.git
cd display-placer-auto
chmod +x display-placer-auto
```

### 方法3: システムへのインストール
```bash
# ~/bin にインストール
mkdir -p ~/bin
cp display-placer-auto ~/bin/
chmod +x ~/bin/display-placer-auto

# PATHを通す（~/.zshrc に追記）
echo 'export PATH="$HOME/bin:$PATH"' >> ~/.zshrc
source ~/.zshrc
```

## 使用方法

### 基本コマンド

```bash
# ミラーリングモード（デフォルト）
./display-placer-auto
# または
./display-placer-auto mirror

# 復元モード
./display-placer-auto restore

# ヘルプ表示
./display-placer-auto --help

# バージョン表示
./display-placer-auto --version
```

### 実行例

```bash
$ ./display-placer-auto mirror
[INFO] Getting current display configuration...
[INFO] Built-in display: 1512x982@120Hz (ID: 37D8832A...)
[INFO] External display: 1920x1080@30Hz (ID: B262BF63...)
[INFO] Switching to mirror mode (external display primary)...
[SUCCESS] Mirror mode activated successfully
[SUCCESS] External display is now primary with mirroring enabled

$ ./display-placer-auto restore
[INFO] Getting current display configuration...
[INFO] Built-in display: 1512x982@120Hz (ID: 37D8832A...)
[INFO] External display: 1920x1080@30Hz (ID: B262BF63...)
[INFO] Restoring original configuration (built-in primary)...
[SUCCESS] Original configuration restored successfully
[SUCCESS] Built-in display is now primary, external display extended
```

## 仕組み

1. **動的検出**: `displayplacer list`を実行してディスプレイ情報を解析
2. **ID抽出**: 内蔵ディスプレイと外部ディスプレイを自動識別
3. **コマンド生成**: 取得した情報を元に適切な`displayplacer`コマンドを構築
4. **フォールバック**: 失敗時はPoC検証済みの安全な設定値を使用

## 対応環境

### テスト済み環境
- macOS 15.6.x (Sequoia)
- MacBook + 28インチ外部ディスプレイ
- displayplacer (Homebrew版)

### 制約事項
- MacBook + 外部ディスプレイ1台の構成を想定
- 外部ディスプレイの位置は固定（origin:(-213,-1080)）
- displayplacerが事前にインストールされている必要あり

## トラブルシューティング

### displayplacer not found エラー
```bash
brew install displayplacer
```

### ディスプレイが見つからないエラー
- 2台以上のディスプレイが接続されているか確認
- 外部ディスプレイの電源が入っているか確認

### 設定が適用されない
- システム環境設定 > ディスプレイで手動確認
- フォールバック機能が自動実行される場合は、ログメッセージを確認

## 開発・カスタマイズ

### ディレクトリ構成
```
display-placer-auto/
├── display-placer-auto    # メインスクリプト
├── requirements.md        # 要求仕様書
├── design.md             # 設計書
├── poc.md                # PoC検証結果  
└── README.md             # このファイル
```

### カスタマイズ例
外部ディスプレイの位置を変更したい場合は、`execute_restore()`関数内の`origin:(-213,-1080)`を調整してください。

## ライセンス

MIT License

## 作者

[Your Name]

## 貢献

Issue報告やPull Requestを歓迎します！

---

**注意**: このツールは個人的な使用を想定しており、システムの表示設定を変更します。使用前にディスプレイ設定をメモしておくことをお勧めします。