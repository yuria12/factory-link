# FactoryLink

FactoryLinkは、工場・研究所・営業部・情報システム部など、複数部門に分散しているデータをSalesforceへ集約し、部門間の情報共有・業務自動化・可視化を支援する学習用業務改善システムです。

## 目的

- 部門ごとに分散したデータの一元管理
- Excel、メール、共有フォルダに依存した情報連携の削減
- Flowを利用した定型業務の自動化
- レポート・ダッシュボードによる状況把握の迅速化

## MVPで扱う業務

情報システム部が部門・商品などの共通マスタを管理し、各部門が同じマスタを参照できる状態を整えます。そのうえで、営業部による受注登録を起点に、在庫確認、工場での在庫管理、研究所での品質検査、不良品管理、管理者向けダッシュボードまでを一連の業務として扱います。

## ドキュメント

- [コンセプト](docs/01_concept.md)
- [MVP業務シナリオ](docs/02_business_scenario.md)
- [オブジェクト設計](docs/03_object_design.md)

## 技術要素

- Salesforce Developer Edition
- Salesforce CLI / Salesforce Extensions for VS Code
- Salesforce Flow
- レポート・ダッシュボード
- CSVデータ取込
- Git / GitHub

## プロジェクト構成

- `force-app/main/default/`：Salesforceメタデータ
- `config/`：Salesforce DX設定
- `data/sample/`：取込順をファイル名で示した架空のサンプルCSV
- `scripts/`：SOQL・ApexおよびCSV取込・Upsertを補助する実行スクリプト
- `docs/`：コンセプト・業務・設計資料
- `sfdx-project.json`：Salesforceプロジェクト設定

サンプルCSVは`01_departments.csv`から`07_quality_inspections.csv`までの連番とし、参照先となるマスタデータから順番に取り込める構成にします。MVPではData Loaderを使って取り込み、不良品データは不合格の品質検査からFlowで生成します。CLIで再現可能にする段階では`scripts/data/`へ取込・Upsert補助スクリプトを配置します。


## 注意

本プロジェクトでは生成したサンプルCSVを利用します。Salesforceの認証情報、アクセストークン、実在する顧客・製品・個人情報はリポジトリへ保存しません。
