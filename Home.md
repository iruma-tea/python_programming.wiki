Welcome to the python_programming wiki!

# はじめに

## 環境構築手順 [前提] 
- wsl2(ubuntu)
  - python
- vscode

## 環境構築手順
1. 仮想環境の構築
   以下のコマンドで仮想環境を作成する
   ```Python
   python -m venv .venv
   ```
2. 「.env」ファイルの作成
    ```
    コマンド: touch .env
    コマンド: vi .env
    # 編集内容
    VIRTUAL_ENV="${workspaceFolder}/.venv
    PATH="$VIRTUAL_ENV/bin:$PATH"
    ```
3. 「.flake8」ファイルの作成
    ```
    コマンド: touch .flake8
    コマンド: vi .flake8
    # 編集内容
    [flake8]
    max-line-length = 119
    ignore = E501 F401 F541
    ```
4. 「.gitignore」ファイルの作成
    ```
    コマンド: touch .gitignore
    コマンド: vi .gitignore
    # 編集内容
    # 必要に応じて足してください。
    .vscode
    __pycache__
    ```
5. 「xxxx.code-workspace」ファイルの作成(vscodeのワークスペースファイルのsettingsの編集)
    ```
	"settings": {
		"workbench.iconTheme": "vscode-icons",
		"workbench.colorTheme": "Monokai",
		"files.encoding": "utf8",
		"files.eol": "\n",
		"editor.formatOnSave": true,
		"python.envFile": "${workspaceFolder}/.env",
		"python.defaultInterpreterPath": "${workspaceFolder}/.venv/bin/python",
		"python.analysis.extraPaths": [
			"${workspaceFolder}/.venv/lib/python3.13/site-packages"
		],
		"python.analysis.autoImportCompletions": true,
		"python.analysis.indexing": true,
		"terminal.integrated.env.linux": {
			"VIRTUAL_ENV": "${workspaceFolder}/.venv",
			"PATH": "${workspaceFolder}/.venv/bin:${env:PATH}"
		},
		"[python]": {
			"diffEditor.ignoreTrimWhitespace": false,
			"editor.defaultColorDecorators": "never",
			"gitlens.codeLens.symbolScopes": [
				"!Module"
			],
			"editor.formatOnType": true,
			"editor.wordBasedSuggestions": "off"
		}
	}
    ```
6. vscode プロジェクトのデフォルトPythonインタプリタを選択する
   1. 「Ctrl + Shift + P」
   2. Python: インタープリタを選択
      1. →　プロジェクトのデフォルトインタープリタを選択
   3. vscodeを再起動