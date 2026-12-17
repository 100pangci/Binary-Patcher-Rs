# Binary Patcher

<a name="project-top"></a>

<p align="center"><img src=".github/readme-banner.svg" width="100%" alt="Developer tools / Rust — Ship only the difference"></p>

<p align="center"><a href="README.en.md">English</a> · <a href="README.md">简体中文</a> · <strong>日本語</strong></p>

<p align="center"><a href="#guide-3">インストール</a> &nbsp; · &nbsp; <a href="#guide-4">クイックスタート</a> &nbsp; · &nbsp; <a href="#guide-1">機能</a></p>

---

バイナリパッチを作成・適用するためのツールです。ディレクトリ全体のパッチワークフローに対応しています。
パッチエンジンには [HDiffPatch](https://github.com/sisong/HDiffPatch) を使用し、FFI 静的リンクで統合。ビルド時に自動的に C ライブラリをダウンロードしてコンパイルします。

<a name="guide-1"></a>

## 機能

- **単一ファイルパッチ** — 2 つのファイル間でパッチの作成・適用
- **ディレクトリバンドル** — `Old/` と `New/` を比較し、`manifest.json` + パッチ + 新規ファイルを自動生成
- **ファイル名マッピング** — 任意の `file-map.json` で `Old/A -> New/B` を明示し、リネームされたファイルを削除 + 追加ではなく差分として扱う
- **ワンクリック適用** — `apply_patch` がマニフェストを読み取り、SHA256 検証、バックアップ、パッチ適用を実行
- **ワンクリックロールバック** — `rollback_patch` がバックアップを復元し、追加されたファイルを削除
- **適応型メモリ/ストリーミング** — `--mode auto` はメモリ優先、OOM 時にファイル単位で自動ストリーミングに切替
- **低メモリストリーミング** — `--mode stream` でファイルストリームモードを強制、大容量ファイル向けにメモリ使用量を削減
- **安全保証**：
  - パストラバーサル対策（`../` を拒否）
  - パッチ前後での SHA256 検証
  - 検証失敗時に自動ロールバック
  - タイムスタンプ付きバックアップ（上書き防止）
  - マニフェストのフォーマット検証

## バイナリ

| ファイル | 用途 |
|----------|------|
| `binary_patcher` | パッチの作成（単一ファイルおよびディレクトリバンドル） |
| `apply_patch` | パッチバンドルをターゲットディレクトリに適用 |
| `rollback_patch` | 適用済みのパッチバンドルをロールバック |

<a name="guide-3"></a>

## インストール

### ソースからビルド

```sh
git clone https://github.com/100pangci/binary_patcher.git
cd binary_patcher
cargo build --release
```

ビルド時に HDiffPatch C ライブラリを自動ダウンロードし静的リンクします。追加の依存関係は不要です。
コンパイルされたバイナリは `target/release/` に配置されます。

### パッケージ

`scripts/build.ps1` を実行すると、`Releases/binary_patcher_toolkit.zip` にパッケージ化します：

```powershell
.\scripts\build.ps1
```

<a name="guide-4"></a>

## クイックスタート

### 1. ディレクトリパッチバンドルを生成

ディレクトリ構成：

```
Old/          ← 旧バージョンを配置
New/          ← 新バージョンを配置
Patch/        ← 自動生成
```

**初回実行：**

```sh
binary_patcher
```

`Old/`、`New/`、`Patch/` ディレクトリが自動生成されます。`Old/` に旧バージョン、`New/` に新バージョンを配置してください。

**2 回目の実行：**

```sh
binary_patcher
```

`Old/` と `New/` をスキャンし、各ファイルの SHA256 を計算して比較し、以下を生成します：

- `Patch/manifest.json` — 変更マニフェスト
- `Patch/**/*.patch` — 変更ファイルのバイナリパッチ
- `Patch/**/*.new` — 新規ファイルのコピー
- `Patch/README.txt` — エンドユーザー向け説明書

### 2. パッチバンドルを適用

```
旧バージョンのルート/
├── apply_patch
├── Patch/
│   ├── manifest.json
│   ├── ... .patch
│   └── ... .new
```

```sh
./apply_patch
```

以下の処理が実行されます：

1. 各ファイルが `old_sha256` と一致するか検証
2. 元のファイルを `*.backup_before_patch` としてバックアップ
3. HDiffPatch エンジンでパッチを適用
4. 出力が `new_sha256` と一致するか検証
5. 新規ファイルをコピー、削除されたファイルを削除

### 3. ロールバック

```sh
./rollback_patch
```

`*.backup_before_patch` バックアップを復元し、パッチで追加されたファイルを削除します。

### 4. ファイル名マッピング（rename-aware diff）

同じ論理ファイルが旧バージョンと新バージョンで異なるファイル名・拡張子を使う場合、
既定では「旧ファイルを削除 + 新ファイルを追加」と判定され、新ファイルはパッチバンドルに
丸ごとコピーされます。2 つの異なるパスを同じ論理ファイルとしてバイナリ差分にしたい場合は、
ワークスペース直下に任意の `file-map.json` を置いてマッピングを明示します：

```text
Old/
└── data/
    └── package.bin

New/
└── data/
    └── package_v2.dat

file-map.json
```

```json
{
  "mappings": [
    {
      "old": "data/package.bin",
      "new": "data/package_v2.dat"
    }
  ]
}
```

これにより Binary Patcher は 2 つのパスを同じ論理ファイルとしてバイナリ差分を生成し、
旧ファイルの削除・新ファイルの追加としては扱いません。

> ファイルマッピングは**差分ベースファイル**を指定するだけであり、マッピング元ファイルは
> 既定で保持されます。破壊的なファイルリネームではありません。
> （mapping source is preserved; this is a cross-name diff base mapping, not a destructive filesystem rename.）

生成されるマニフェストは次の形式です：

```json
{
  "path": "data/package_v2.dat",
  "source_path": "data/package.bin",
  "old_sha256": "...",
  "new_sha256": "...",
  "patch_file": "data/package_v2.dat.patch"
}
```

既定（`delete_source: false`）の場合：

- 適用時：マッピング元ファイルは**差分入力としてのみ使用され、変更・バックアップ・削除されません**。ターゲットは差分から生成され（既存のターゲットは先にバックアップ）、SHA256 で検証されます。
- ロールバック時：ターゲットを削除するか、適用前に存在していた場合は元の内容を復元します。マッピング元ファイルは常にそのまま残ります。
- マッピングのソース/ターゲットパスは通常スキャンから**完全に除外**されます：`New/` に残っているマッピング元の同名ファイルは「変更なし」として扱われ、新規ファイルとして全量コピーされず、適用後もそのまま存在します。

適用成功後にマッピング元ファイルを削除したい場合（従来のリネーム相当）は、そのマッピングに
明示的にフラグを付けます：

```json
{
  "mappings": [
    {
      "old": "data/package.bin",
      "new": "data/package_v2.dat",
      "delete_source": true
    }
  ]
}
```

- `delete_source: true` の場合、Apply はまず差分でターゲットを生成し SHA256 を検証します。**検証成功後にのみソースを削除**します。削除前にソースをバックアップするため、自動ロールバックと rollback_patch で完全に復元できます。
- `delete_source: true` は `New/` に同名ソースが存在しないことが必要です（存在すると適用結果が `New/` と一致しないため、スキャン段階でエラーになります）。
- 省略時は `false` として扱われ、旧 `file-map.json` と旧 manifest と互換です。
- 通常の同パス変更エントリでは `delete_source: true` を使用できません。

その他の規則：

- マッピングターゲットが `Old/` に既に存在する場合、その内容はマッピング結果で上書きされます（適用前にバックアップ、ロールバック時に復元）。削除扱いにはなりません。
- 内容が完全に同一でファイル名だけが異なる場合にも対応します（最小の差分パッチを生成）。
- マッピングは**自動推測されません**。ファイル名・拡張子・サイズ・ハッシュから推測することはありません。
- パスは `Old/` と `New/` からの相対パスで、`/` 区切りを使用します（Windows の `\` は正規化され、`./` と重複セパレータは折り畳まれます）。
- 検証は厳格です：両方のファイルが存在すること、1 つの旧ファイルを複数の新ファイルに、複数の旧ファイルを 1 つの新ファイルにマッピングできないこと、`old == new`（正規化後に同一、Windows / macOS で大文字小文字のみ異なる場合を含む）はエラーとなり削除を促すこと、連鎖マッピング（A→B かつ B→C）は拒否されます。
- `New/` にマッピング元と同名のファイルが存在する場合、内容は `Old/` と完全に一致している必要があります（一致しない場合はエラー。マッピング元は変更されない差分ベースです）。
- パス安全性は既存の仕組みを再利用し、`../`・絶対パス・シンボリックリンク・パス脱出を拒否します。
- `file-map.json` が存在しない場合、動作は旧バージョンと完全に同じです（オプトイン）。

## CLI リファレンス

### `binary_patcher`

| コマンド | 説明 |
|----------|------|
| （引数なし） | ワークスペースモード：`Old/`/`New/`/`Patch/` を初期化し、バンドルを生成 |
| `create <旧> <新> <パッチ>` | 2 つのファイルから単一のパッチファイルを作成 |
| `apply <旧> <パッチ> <出力>` | 単一のパッチファイルを適用 |
| `bundle --base-dir <パス>` | 指定したワークスペースディレクトリでバンドルを生成 |
| `--mode auto/stream/memory` | 差分モード：`auto` 自動選択（デフォルト）、`stream` 低メモリストリーミング、`memory` 全メモリ高品質 |
| `--format precise/fast` | 差分アルゴリズム：`precise` suffix-string（パッチ小、デフォルト）、`fast` hash（高速） |

### `apply_patch`

| 引数 | 説明 |
|------|------|
| `--base-dir <パス>` | 旧バージョンのルートディレクトリ（`Patch/` を含む必要あり）、デフォルトは `.` |

```sh
./apply_patch
```

### `rollback_patch`

| 引数 | 説明 |
|------|------|
| `--base-dir <パス>` | 旧バージョンのルートディレクトリ（`Patch/` を含む必要あり）、デフォルトは `.` |

```sh
./rollback_patch
```

## プロジェクト構造

```
.
├── build.rs                 # ビルドエントリ（build_script/ に委譲）
├── build_script/            # ビルドモジュール
│   ├── mod.rs               # ビルドオーケストレーション
│   ├── download.rs          # HDiffPatch / zlib を自動ダウンロード（inflate のみ）
│   └── compile.rs           # C/C++ コンパイル
├── e2e.ps1                  # エンドツーエンド CLI テスト（Windows）
├── e2e.sh                   # エンドツーエンド CLI テスト（Linux）
├── LICENSE                  # MPL-2.0
├── README.md                # 中文
├── README.en.md             # English
├── README.ja.md             # 日本語
├── .github/workflows/
│   ├── ci.yml               # CI: cargo check（Linux）+ test（マルチプラットフォーム）
│   └── build.yml            # Release: ビルド → パッケージ → GitHub Release
├── scripts/
│   ├── build.ps1            # Windows ワンクリックビルド + パッケージ
│   └── gen_test_data.ps1    # テストデータ生成スクリプト
├── vendor/
│   └── hdiffpatch-sys/      # HDiffPatch C/C++ ラッパーコード
├── Cargo.toml
├── src/
│   ├── lib.rs               # ライブラリルート、全モジュールを公開
│   ├── main.rs              # binary_patcher エントリポイント
│   ├── backup.rs            # ファイルバックアップと復元
│   ├── bin/
│   │   ├── apply_patch.rs   # apply_patch エントリポイント
│   │   └── rollback_patch.rs# rollback_patch エントリポイント
│   ├── cli.rs               # コマンドライン引数解析（clap）
│   ├── ffi.rs               # HDiffPatch C ライブラリ FFI バインディング
│   ├── file_map.rs          # file-map.json の読み込みと明示マッピングの検証
│   ├── fmt.rs               # フォーマットユーティリティ（ファイルサイズ、端末一時停止）
│   ├── fs.rs                # ファイルシステム走査とマッピング
│   ├── hash.rs              # SHA256 ハッシュ計算
│   ├── hdiffpatch.rs        # パッチ作成・適用のラッパー
│   ├── manifest.rs          # マニフェスト型、JSON シリアライズ、検証
│   ├── path.rs              # 安全なパス解決とトラバーサル対策
│   ├── bundle.rs            # バンドル作成（Old/New → Patch）
│   ├── apply.rs             # バンドル適用ロジック
│   └── rollback.rs          # バンドルロールバックロジック
└── tests/
    ├── common/mod.rs       # テスト共通ヘルパー（ワークスペース構築、ファイル走査、ツリーコピー）
    ├── unit_fmt.rs         # format_size ユニットテスト
    ├── unit_hash.rs        # SHA256 ユニットテスト
    ├── unit_path.rs        # 安全なパス解決ユニットテスト
    ├── unit_fs.rs          # ファイルシステム走査・マッピングユニットテスト
    ├── unit_file_map.rs    # file-map.json ロード・検証ユニットテスト
    ├── unit_manifest.rs    # マニフェスト検証・ロードユニットテスト
    ├── unit_backup.rs      # バックアップ・復元ユニットテスト
    ├── workflow.rs         # エンドツーエンド統合テスト
    └── workflow_mapping.rs # ファイル名マッピングのエンドツーエンド統合テスト
```

## セキュリティ

| 機能 | 説明 |
|------|------|
| **パストラバーサル対策** | マニフェスト内の全パスを検証し、`../` によるエスケープを拒否 |
| **マニフェスト検証** | ロード時にスキーマ、フィールド型、フォーマットバージョンを検証し、パッチリソースの重複も拒否 |
| **マッピング検証** | `file-map.json` で一対一マッピング、ファイル存在、パス安全性を厳格に検証。マッピングは自動推測しない |
| **SHA256 検証** | パッチ前後でファイルの SHA256 を検証し、不一致時は自動ロールバック |
| **安全なバックアップ** | `.backup_before_patch` サフィックスを使用し、既存時はタイムスタンプを追加 |

## 開発

### 環境要件

- Rust 2024 edition（MSRV 1.85+）

### コマンド

```sh
# ビルド
cargo build

# 全テスト実行（ユニット + 統合）
cargo test

# 統合テストのみ詳細出力
cargo test --test workflow -- --nocapture

# リリースビルド
cargo build --release
```

### Windows ワンクリックビルド

```powershell
.\scripts\build.ps1
```

スクリプトの自動処理：
1. `cargo build --release` で 3 つのバイナリをコンパイル（ビルド時に HDiffPatch C ライブラリを自動DL・コンパイル）
2. `Releases/binary_patcher_toolkit.zip` にパッケージ

### CI / CD

このプロジェクトは GitHub Actions を使用しています：

| ワークフロー | トリガー | 内容 |
|-------------|----------|------|
| **CI** | push / PR | `cargo check`（Linux）+ `cargo test`（Windows / Linux / macOS） |
| **Build & Release** | tag `v*` / 手動 | `cargo build --release` → HDiffPatch ツールをダウンロード → パッケージ → GitHub Release に公開 |

### TODO

- [x] プレビルドバイナリの提供

## 技術スタック

| 分野 | 選定 |
|------|------|
| 言語 | Rust（edition 2024） |
| CLI フレームワーク | clap（derive モード） |
| シリアライズ | serde + serde_json |
| ハッシュ | SHA-256（ring + hex、アセンブリ最適化） |
| ディレクトリ走査 | walkdir |
| 時間処理 | chrono |
| TTY 検出 | std::io::IsTerminal（標準ライブラリ） |
| エラーハンドリング | anyhow |
| ビルド依存 | cc（C/C++ コンパイル）、reqwest + zip（HDiffPatch 自動DL） |
| パッチエンジン | [HDiffPatch](https://github.com/sisong/HDiffPatch)（FFI 静的リンク） |

## ライセンス

[Mozilla Public License 2.0](LICENSE) のもとで公開されています。

## 謝辞

- [HDiffPatch](https://github.com/sisong/HDiffPatch) — バイナリ差分・パッチエンジン
- オリジナルの [binary_patcher](https://github.com/100pangci/binary_patcher) Python プロジェクト

---

<p align="center"><a href="https://github.com/100pangci">100pangci</a> &nbsp; · &nbsp; <a href="#project-top">↑ Binary-Patcher-Rs</a></p>
