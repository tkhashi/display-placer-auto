# DisplayPlacer CLI ラッパーツール - 設計書（シェルスクリプト版）

## 設計方針
**「まず動く」ことを最優先に、シェルスクリプトで極力シンプルなCLIツールを開発**

### 技術スタック
- **言語**: Bash/Zsh Shell Script
- **実行環境**: macOS (Zsh)
- **依存関係**: displayplacer（Homebrew）
- **デプロイ対象**: macOS 10.14+ (Mojave以降)

### シェルスクリプトを選択する理由
- ✅ **開発速度**: Golangよりも高速実装可能
- ✅ **環境依存問題なし**: macOSにデフォルトで存在
- ✅ **設定不要**: Go環境構築やビルド不要
- ✅ **デバッグが容易**: 直接実行・確認可能
- ✅ **配布が簡単**: 単一ファイルで完結

## 実装完了: display-placer-auto

### コマンド構造
```bash
display-placer-auto {mirror|restore|--help|--version}
```

### 主要機能
1. **mirror**: 外部ディスプレイを主ディスプレイにしてミラーリング
2. **restore**: 元の拡張構成に復元（MacBook主、外部拡張）
3. **--help**: 使用方法表示
4. **--version**: バージョン情報表示

## アーキテクチャ概要

### ファイル構成
```
display-placer-auto        # メインスクリプト（実行可能）
├── ヘルプ機能
├── バージョン表示
├── ディスプレイ情報解析
├── mirror コマンド実装
├── restore コマンド実装
└── エラーハンドリング
```

## 実装詳細

### 5.1 ディスプレイID管理（動的取得）
```bash
# displayplacer list の出力を解析してディスプレイ情報を取得
parse_displays() {
    local temp_file="/tmp/display_list_$$"
    
    # displayplacer list実行
    displayplacer list > "$temp_file"
    
    # MacBook built-in screenの位置を特定
    local builtin_line_num=$(grep -n "MacBook built in screen" "$temp_file" | cut -d: -f1)
    local external_line_num=$(grep -n "external screen" "$temp_file" | cut -d: -f1)
    
    # IDを抽出
    BUILTIN_ID=$(sed -n "1,${builtin_line_num}p" "$temp_file" | grep "Persistent screen id:" | tail -1 | cut -d' ' -f4)
    EXTERNAL_ID=$(sed -n "1,${external_line_num}p" "$temp_file" | grep "Persistent screen id:" | tail -1 | cut -d' ' -f4)
    
    # 解像度・リフレッシュレートを抽出
    BUILTIN_RES=$(sed -n "${builtin_start},${builtin_end}p" "$temp_file" | grep "Resolution:" | head -1 | cut -d' ' -f2)
    BUILTIN_HZ=$(sed -n "${builtin_start},${builtin_end}p" "$temp_file" | grep "Hertz:" | head -1 | cut -d' ' -f2)
    EXTERNAL_RES=$(sed -n "${external_start},${external_end}p" "$temp_file" | grep "Resolution:" | tail -1 | cut -d' ' -f2)
    EXTERNAL_HZ=$(sed -n "${external_start},${external_end}p" "$temp_file" | grep "Hertz:" | tail -1 | cut -d' ' -f2)
}
```

### 5.2 コマンド実行ロジック（動的ID使用）
```bash
# 外部主体ミラーリングモード
execute_mirror() {
    parse_displays
    
    local cmd="displayplacer \"id:${EXTERNAL_ID}+${BUILTIN_ID} res:${EXTERNAL_RES} hz:${EXTERNAL_HZ} color_depth:8 enabled:true scaling:on origin:(0,0) degree:0\""
    
    eval "$cmd"
}

# 元設定復元モード
execute_restore() {
    parse_displays
    
    local cmd="displayplacer \"id:${BUILTIN_ID} res:${BUILTIN_RES} hz:${BUILTIN_HZ} color_depth:8 enabled:true scaling:on origin:(0,0) degree:0\" \"id:${EXTERNAL_ID} res:${EXTERNAL_RES} hz:${EXTERNAL_HZ} color_depth:8 enabled:true scaling:on origin:(-213,-1080) degree:0\""
    
    eval "$cmd"
}
```

### 5.3 エラーハンドリングとフォールバック
```bash
# エラーハンドリング強化版
execute_restore() {
    # Step 1: 動的取得を試行
    if ! parse_displays; then
        log_warning "Dynamic parsing failed, trying fallback configuration..."
        execute_restore_fallback
        return
    fi
    
    # Step 2: 動的実行
    local cmd="displayplacer ..."
    if eval "$cmd"; then
        log_success "Original configuration restored successfully"
    else
        log_warning "Dynamic restore failed, trying fallback configuration..."
        execute_restore_fallback
    fi
}

# ハードコーデッドID使用のフォールバック（PoC検証済み）
execute_restore_fallback() {
    local fallback_cmd="displayplacer \"id:37D8832A-2D66-02CA-B9F7-8F30A301B230 res:1512x982 hz:120 color_depth:8 enabled:true scaling:on origin:(0,0) degree:0\" \"id:B262BF63-DDF1-4234-B62B-E355997E0D80 res:1920x1080 hz:30 color_depth:8 enabled:true scaling:on origin:(-213,-1080) degree:0\""
    
    eval "$fallback_cmd"
}
```

### 5.4 CLI インターフェース
```bash
# カラー出力
RED='\033[0;31m'
GREEN='\033[0;32m'
YELLOW='\033[1;33m'
BLUE='\033[0;34m'
NC='\033[0m'

log_info() {
    echo -e "${BLUE}[INFO]${NC} $1"
}

log_success() {
    echo -e "${GREEN}[SUCCESS]${NC} $1"
}

log_warning() {
    echo -e "${YELLOW}[WARNING]${NC} $1"
}

log_error() {
    echo -e "${RED}[ERROR]${NC} $1" >&2
}
```

### 5.5 検証機能
```bash
check_displayplacer() {
    if ! command -v displayplacer &> /dev/null; then
        log_error "displayplacer is not installed"
        log_error "Please install it with: brew install displayplacer"
        exit 1
    fi
}

# ディスプレイ数チェック
if [[ "$display_count" -lt 2 ]]; then
    log_error "Need at least 2 displays, found: $display_count"
    exit 1
fi
```

## テスト結果

### 動作確認済み機能
✅ **mirror コマンド**: 外部ディスプレイ主体のミラーリング成功  
✅ **restore コマンド**: 元構成への復元成功（フォールバック機能含む）  
✅ **動的ID取得**: displayplacer list解析による自動検出  
✅ **エラーハンドリング**: 適切なログ出力と処理継続  
✅ **CLI機能**: ヘルプ、バージョン表示、カラー出力  

### 検証環境
- **macOS**: 15.6.x
- **Hardware**: MacBook + 28インチ外部ディスプレイ
- **displayplacer**: Homebrew版

## 使用方法

### 基本コマンド
```bash
# 実行権限付与
chmod +x display-placer-auto

# ミラーリングモード（外部ディスプレイ主体）
./display-placer-auto mirror

# 元設定に復元（MacBook主体）
./display-placer-auto restore

# ヘルプ表示
./display-placer-auto --help

# バージョン表示
./display-placer-auto --version
```

### インストール
```bash
# ホームディレクトリまたは任意の場所に配置
cp display-placer-auto ~/bin/
chmod +x ~/bin/display-placer-auto

# PATHを通す場合
export PATH="$HOME/bin:$PATH"
```

## 制約事項と今後の拡張

### 現在の制約
- **2画面構成専用**: MacBook + 外部ディスプレイ1台
- **固定座標**: 外部ディスプレイ位置が固定（`origin:(-213,-1080)`）
- **macOS専用**: displayplacer依存

### 今後の拡張可能性
- **3画面以上対応**: 複数外部ディスプレイの管理
- **座標自動計算**: 動的な画面配置
- **設定保存機能**: 複数プロファイルの管理
- **GUI版**: SwiftUI実装によるビジュアル操作

## まとめ

シェルスクリプト実装により、**3-5時間の開発時間で完全に動作するCLIツール**が完成しました。Golang実装と比較して以下のメリットを実現：

- ✅ **高速開発**: 設定不要で即座に実装開始
- ✅ **シンプルな配布**: 単一ファイルのコピーのみ
- ✅ **環境非依存**: macOS標準環境で動作
- ✅ **保守性**: 可読性の高いシェルスクリプト