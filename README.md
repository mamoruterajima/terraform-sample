# terraform-sample

Terraform を用いて AWS 上に S3 バケットを構築するサンプルプロジェクトです。  
Infrastructure as Code（IaC）の基本概念を理解し、実務を想定した Terraform 運用の基礎を身につけることを目的としています。

---

## プロジェクト概要

本プロジェクトでは以下を実施しています。

- Terraform による AWS リソースのコード管理
- provider / resource 定義の理解
- Terraform の基本操作（init / plan / apply / destroy）
- GitHub を用いた構成管理

対象リソースとして、AWS S3 バケットを作成しています。

---

## 想定ユースケース（実務目線）

- インフラ構成をコードで管理し、再現性を担保したい場合
- 手作業による AWS リソース作成を排除したい場合
- Terraform の導入検証・学習用の最小構成として

---

## 使用技術・ツール

- Terraform
- AWS（S3）
- AWS CLI
- Git / GitHub

---

## ディレクトリ構成

```
.
├── main.tf               # S3 バケット定義
├── .terraform.lock.hcl   # Provider バージョン固定
└── .gitignore            # Terraform 実行時の生成物を除外


## 設計・実装のポイント
.terraform ディレクトリは Git 管理対象外とし、実行環境依存のファイルを排除

.terraform.lock.hcl は provider のバージョン差異による挙動差を防ぐため管理対象に含める

Terraform の state はローカル管理とし、まずは基本動作の理解を優先

## セットアップ手順

1. リポジトリのクローン
git clone https://github.com/mamoruterajima/terraform-sample.git
cd terraform-sample

2. Terraform 初期化
terraform init

3. 実行計画の確認
terraform plan

4. リソース作成
terraform apply

5. リソース削除
terraform destroy


## 今後の改善予定
・変数（variables.tf）による設定値の外部化
・backend を S3 + DynamoDB に変更し、state のリモート管理を実装
・IAM / CloudWatch など他 AWS リソースの追加
・モジュール化による再利用性向上

## 学習目的・得られた知見
・Terraform による AWS リソース管理の基本フローを理解
・GitHub を用いた IaC の管理方法を習得
・実務での Terraform 利用を想定した構成・運用の考え方を整理
