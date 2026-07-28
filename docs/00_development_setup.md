# FactoryLink 開発環境・再開手順

FactoryLinkの開発を再開するときに使用する手順をまとめます。

## 1. プロジェクトをVS Codeで開く

Ubuntu（WSL）のターミナルで実行します。

```bash
cd /home/ymyr/dev/salesforce-portfolio/factory-link
code .
```

VS Code左下に`WSL: Ubuntu`と表示されていることを確認します。

## 2. Gitの状態を確認する

作業開始前に、現在のブランチと未コミット変更を確認します。

```bash
git status --short --branch
```

ブランチを切り替える前に、意図しない未コミット変更がないことを確認します。

## 3. Salesforce CLIの接続状態を確認する

```bash
sf org list
```

組織エイリアス`FactoryLinkDev`のStatusが`Connected`なら、再認証は不要です。

## 4. Salesforceをブラウザで開く

```bash
sf org open --target-org FactoryLinkDev
```

CLIが認証済みのDeveloper Editionをブラウザで開きます。

## 5. 再認証が必要な場合

`sf org list`で組織が表示されない場合や、接続エラーになる場合だけ実行します。

```bash
sf org login web \
  --alias FactoryLinkDev \
  --set-default \
  --instance-url https://login.salesforce.com
```

ブラウザが開いたら、Developer Editionへログインしてアクセスを許可します。

認証後、次のコマンドで確認します。

```bash
sf org list
sf config get target-org
```

## 6. 終了時

Salesforceの設定はクラウド上に保存されるため、ブラウザとVS Codeはそのまま閉じて問題ありません。


