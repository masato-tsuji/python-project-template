最高です。では、**“どこで `pip install -e .` を実行するか”**の答えと、  
**Markdown テンプレート**＋**プロジェクト初期化スクリプト（bash / Windows PowerShell & 参考: cmd）**をまとめてお渡しします。

---

## まず結論：`pip install -e .` をどこで実行？

- **プロジェクトのルート（`pyproject.toml` が置いてあるディレクトリ）**で実行します。  
  例：`~/repositories/tecsdb-conv` に `pyproject.toml` を作成後、そこで  
  ```bash
  source .venv/bin/activate   # 既に有効なら不要
  pip install -e .
  ```
- VS Code でも**同じ venv をカーネルに選択**した状態で、**ターミナルをプロジェクトルートに開いて**実行すればOKです。
- 以後、どこに Notebook があっても `import tecsdb_conv` が通ります（editable install の効果）。

---

# 1) プロジェクト README 用 Markdown テンプレート

> 新規プロジェクトを素早く同じ流儀で立ち上げるためのテンプレートです。  
> 配布名（pip install 名）はハイフン可：`my-project`、インポート名（パッケージ名）はアンダースコア：`my_project` が定石です。

```markdown
# プロジェクト名（例：tecsdb-conv）

## 目的
（プロジェクトの概要・目的を1〜3行で）

## 推奨レイアウト（src レイアウト）
```
<repo-root>/
├─ pyproject.toml
├─ src/
│   └─ my_project/            # ← インポート名（小文字+_）
│       ├─ __init__.py
│       ├─ main.py            # ← CLI のエントリポイント
│       └─ ...                # 各モジュール
├─ notebooks/
│   └─ analysis.ipynb
├─ tests/                     # pytest
└─ .venv/                     # venv（任意）
```

## セットアップ
### 1) 仮想環境
```bash
python -m venv .venv
source .venv/bin/activate          # Windows: .venv\Scripts\activate
pip install -U pip setuptools wheel
```

### 2) 開発インストール（editable）
> **必ずプロジェクトルート（pyproject.toml がある場所）で実行**
```bash
pip install -e .
```

### 3) Jupyter / VS Code の準備（任意）
```bash
pip install notebook ipykernel
python -m ipykernel install --user --name my-project --display-name "Python (my-project)"
```

## 使い方
### コマンドライン（エントリポイント）
`pyproject.toml` の `[project.scripts]` に設定した CLI 名で実行:
```bash
my-project --help
```

### Notebook（自動再読み込み）
ノート冒頭に：
```python
%load_ext autoreload
%autoreload 2

import my_project.main as app
app.main()
```
> `from module import func` より `import module as m` を推奨（reload 反映が安定）。

## 開発メモ
- 依存は `pyproject.toml` の `[project].dependencies` に記載。
- テストは `pytest` 推奨。
- フォーマッタ/リンタ（black, isort, ruff, mypy など）は必要に応じて導入。

## pyproject.toml（最小例）
```toml
[build-system]
requires = ["setuptools>=68", "wheel"]
build-backend = "setuptools.build_meta"

[project]
name = "my-project"                 # ← 配布名（pip install 名）
version = "0.1.0"
description = "My Project"
readme = "README.md"
requires-python = ">=3.11"
dependencies = []

[project.scripts]
my-project = "my_project.main:main" # ← エントリポイント（main.py の main 関数）

[tool.setuptools]
package-dir = {"" = "src"}

[tool.setuptools.packages.find]
where = ["src"]
include = ["my_project*"]
```

## main.py（最小例）
```python
# src/my_project/main.py
import argparse

def main(argv=None):
    parser = argparse.ArgumentParser(prog="my-project", description="My CLI")
    parser.add_argument("--dry-run", action="store_true", help="Do not write changes")
    args = parser.parse_args(argv)

    print("[my-project] start")
    if args.dry_run:
        print("dry-run mode")
    # TODO: 実処理
    print("[my-project] done")

if __name__ == "__main__":
    main()
```
```

---

# 2) 初期化スクリプト（bash 版：Linux/macOS/WSL）

> 例：`init_project.sh` として保存し、空のディレクトリで実行します。  
> **引数**：`./init_project.sh <配布名（例 tecsdb-conv）> [インポート名（例 tecsdb_conv）]`  
> 第2引数省略時は、配布名のハイフンをアンダースコアに変えて使います。

```bash
#!/usr/bin/env bash
set -euo pipefail

# ==== 引数処理 ====
DIST_NAME="${1:-}"
if [[ -z "$DIST_NAME" ]]; then
  echo "Usage: $0 <distribution-name> [import-package-name]"
  echo "Example: $0 tecsdb-conv tecsdb_conv"
  exit 1
fi
PKG_NAME="${2:-${DIST_NAME//-/_}}"

echo "== Project scaffold =="
echo "  Distribution (pip name): $DIST_NAME"
echo "  Import package name     : $PKG_NAME"

# ==== ディレクトリ ====
mkdir -p "src/${PKG_NAME}" notebooks tests
touch "src/${PKG_NAME}/__init__.py"

# ==== main.py（サンプル） ====
cat > "src/${PKG_NAME}/main.py" <<'PY'
import argparse

def main(argv=None):
    parser = argparse.ArgumentParser(prog="__CLI_NAME__", description="CLI for __PKG_NAME__")
    parser.add_argument("--dry-run", action="store_true", help="Do not write changes")
    args = parser.parse_args(argv)

    print("[__CLI_NAME__] start")
    if args.dry_run:
        print("dry-run mode")
    # TODO: implement
    print("[__CLI_NAME__] done")

if __name__ == "__main__":
    main()
PY
# 置換
sed -i.bak "s/__CLI_NAME__/${DIST_NAME}/g" "src/${PKG_NAME}/main.py"
sed -i.bak "s/__PKG_NAME__/${PKG_NAME}/g" "src/${PKG_NAME}/main.py"
rm -f "src/${PKG_NAME}/main.py.bak"

# ==== pyproject.toml ====
cat > pyproject.toml <<TOML
[build-system]
requires = ["setuptools>=68", "wheel"]
build-backend = "setuptools.build_meta"

[project]
name = "${DIST_NAME}"
version = "0.1.0"
description = "${DIST_NAME} project"
readme = "README.md"
requires-python = ">=3.11"
dependencies = []

[project.scripts]
${DIST_NAME} = "${PKG_NAME}.main:main"

[tool.setuptools]
package-dir = {"" = "src"}

[tool.setuptools.packages.find]
where = ["src"]
include = ["${PKG_NAME}*"]
TOML

# ==== README.md（ミニ） ====
cat > README.md <<MD
# ${DIST_NAME}

\`\`\`
<repo-root>/
├─ pyproject.toml
├─ src/
│   └─ ${PKG_NAME}/
│       ├─ __init__.py
│       └─ main.py
├─ notebooks/
└─ tests/
\`\`\`

## Setup
\`\`\`bash
python -m venv .venv
source .venv/bin/activate
pip install -U pip setuptools wheel
pip install -e .
\`\`\`

## CLI
\`\`\`bash
${DIST_NAME} --help
\`\`\`
MD

# ==== .gitignore ====
cat > .gitignore <<'GI'
.venv/
__pycache__/
.ipynb_checkpoints/
*.pyc
*.pyo
.DS_Store
GI

# ==== venv 作成 & editable install ====
if [[ ! -d ".venv" ]]; then
  python -m venv .venv
fi
# shellcheck disable=SC1091
source .venv/bin/activate
pip install -U pip setuptools wheel
pip install -e .
pip install -q notebook ipykernel
python -m ipykernel install --user --name "${DIST_NAME}" --display-name "Python (${DIST_NAME})"

echo "== Done =="
echo "Run: source .venv/bin/activate"
echo "CLI: ${DIST_NAME} --help"
```

> 実行例（WSL/Ubuntu 等）  
> ```bash
> chmod +x init_project.sh
> ./init_project.sh tecsdb-conv tecsdb_conv
> ```

---

# 3) 初期化スクリプト（Windows 版：PowerShell 推奨）

> 例：`init_project.ps1` として保存。PowerShell を**管理者でない通常権限**で OK。  
> **引数**：`.\init_project.ps1 <配布名> [インポート名]`  
> 第2引数省略時は、配布名の `-` を `_` に変換して使います。

```powershell
Param(
  [Parameter(Mandatory=$true)][string]$DistName,
  [string]$PkgName
)
if (-not $PkgName) { $PkgName = $DistName -replace '-', '_' }

Write-Host "== Project scaffold ==" -ForegroundColor Cyan
Write-Host "  Distribution (pip name): $DistName"
Write-Host "  Import package name     : $PkgName"

# Folders
New-Item -ItemType Directory -Force -Path "src\$PkgName" | Out-Null
New-Item -ItemType Directory -Force -Path "notebooks","tests" | Out-Null
New-Item -ItemType File -Force -Path "src\$PkgName\__init__.py" | Out-Null

# main.py
@"
import argparse

def main(argv=None):
    parser = argparse.ArgumentParser(prog="$DistName", description="CLI for $PkgName")
    parser.add_argument("--dry-run", action="store_true", help="Do not write changes")
    args = parser.parse_args(argv)

    print("[$DistName] start")
    if args.dry_run:
        print("dry-run mode")
    # TODO: implement
    print("[$DistName] done")

if __name__ == "__main__":
    main()
"@ | Set-Content -Encoding UTF8 "src\$PkgName\main.py"

# pyproject.toml
@"
[build-system]
requires = ["setuptools>=68", "wheel"]
build-backend = "setuptools.build_meta"

[project]
name = "$DistName"
version = "0.1.0"
description = "$DistName project"
readme = "README.md"
requires-python = ">=3.11"
dependencies = []

[project.scripts]
$DistName = "$PkgName.main:main"

[tool.setuptools]
package-dir = {"" = "src"}

[tool.setuptools.packages.find]
where = ["src"]
include = ["$PkgName*"]
"@ | Set-Content -Encoding UTF8 "pyproject.toml"

# README
@"
# $DistName

\`\`\`
<repo-root>/
├─ pyproject.toml
├─ src/
│   └─ $PkgName/
│       ├─ __init__.py
│       └─ main.py
├─ notebooks/
└─ tests/
\`\`\`

## Setup
\`\`\`powershell
py -3 -m venv .venv
.\.venv\Scripts\Activate.ps1
pip install -U pip setuptools wheel
pip install -e .
\`\`\`

## CLI
\`\`\`powershell
$DistName --help
\`\`\`
"@ | Set-Content -Encoding UTF8 "README.md"

# .gitignore
@"
.venv/
__pycache__/
.ipynb_checkpoints/
*.pyc
*.pyo
.DS_Store
"@ | Set-Content -Encoding UTF8 ".gitignore"

# venv & editable install
if (-not (Test-Path ".\.venv")) {
  py -3 -m venv .venv
}
& .\.venv\Scripts\Activate.ps1
pip install -U pip setuptools wheel | Out-Null
pip install -e . | Out-Null
pip install -q notebook ipykernel | Out-Null
python -m ipykernel install --user --name "$DistName" --display-name "Python ($DistName)" | Out-Null

Write-Host "== Done ==" -ForegroundColor Green
Write-Host "Run: .\.venv\Scripts\Activate.ps1"
Write-Host "CLI: $DistName --help"
```

> 実行例：  
> ```powershell
> Set-ExecutionPolicy -Scope CurrentUser RemoteSigned  # 初回のみ必要な場合あり
> .\init_project.ps1 tecsdb-conv tecsdb_conv
> ```

---

## （参考）Windows cmd（バッチ）最小版

> PowerShell が使えない環境向けの簡易版です（機能は最小）。

```bat
@echo off
setlocal enabledelayedexpansion

if "%~1"=="" (
  echo Usage: %~nx0 <distribution-name> [import-package-name]
  exit /b 1
)
set DIST=%~1
set PKG=%~2
if "%PKG%"=="" set PKG=%DIST:-=_%

mkdir src\%PKG% 2>nul
mkdir notebooks 2>nul
mkdir tests 2>nul
type nul > src\%PKG%\__init__.py

> src\%PKG%\main.py echo import argparse
>>src\%PKG%\main.py echo.
>>src\%PKG%\main.py echo def main(argv=None):
>>src\%PKG%\main.py echo^    parser = argparse.ArgumentParser(prog="%DIST%", description="CLI for %PKG%")
>>src\%PKG%\main.py echo^    args = parser.parse_args(argv)
>>src\%PKG%\main.py echo^    print("[%DIST%] done")
>>src\%PKG%\main.py echo.
>>src\%PKG%\main.py echo if __name__ == "__main__":
>>src\%PKG%\main.py echo^    main()

> pyproject.toml echo [build-system]
>>pyproject.toml echo requires = ["setuptools>=68", "wheel"]
>>pyproject.toml echo build-backend = "setuptools.build_meta"
>>pyproject.toml echo.
>>pyproject.toml echo [project]
>>pyproject.toml echo name = "%DIST%"
>>pyproject.toml echo version = "0.1.0"
>>pyproject.toml echo requires-python = ">=3.11"
>>pyproject.toml echo dependencies = []
>>pyproject.toml echo.
>>pyproject.toml echo [project.scripts]
>>pyproject.toml echo %DIST% = "%PKG%.main:main"
>>pyproject.toml echo.
>>pyproject.toml echo [tool.setuptools]
>>pyproject.toml echo package-dir = {"" = "src"}
>>pyproject.toml echo.
>>pyproject.toml echo [tool.setuptools.packages.find]
>>pyproject.toml echo where = ["src"]
>>pyproject.toml echo include = ["%PKG%*"]

REM venv & editable
py -3 -m venv .venv
call .\.venv\Scripts\activate.bat
pip install -U pip setuptools wheel
pip install -e .

echo Done. Run: .\.venv\Scripts\activate.bat
echo CLI: %DIST% --help
```

---

## 使い方（あなたのケース）

- 既存リポジトリ `~/repositories/tecsdb-conv` はそのまま使えます。  
- **パッケージ名**：`tecsdb_conv` を `src/` 直下に作成（もう作成済み想定）。  
- ルートに `pyproject.toml` を置き、**ルートで** `pip install -e .`。  
- エントリポイントは `pyproject.toml` の  
  ```toml
  [project.scripts]
  tecsdb-conv = "tecsdb_conv.main:main"
  ```
  で、`src/tecsdb_conv/main.py` に `main()` を用意してください。  
- Notebook は `%autoreload 2` を使えば、**src の編集がセル再実行で即反映**されます。

---

必要なら、`tecsdb_conv` 内の既存モジュールの import 整理（`from tecsdb_conv import config_db` など）もまとめてパッチ化します。  
まずはテンプレ＆スクリプトを動かしてみて、ひっかかった点を教えてください。すぐ手当てします。