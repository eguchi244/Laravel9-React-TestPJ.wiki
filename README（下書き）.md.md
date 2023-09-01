# LaravelとReactをDockerで導入してみよう!

## 概要
LaravelとReact導入トレーニングとして下記のZennの記事を実施するためのレポジトリーです。  
[LaravelとReactをDockerで導入してみよう!]()

この README は Githubから環境構築するための手順を記載したものです。

## 目的＆内容
LaravelとReactをDockerで構築して以下の内容を実施することを目的とします。

1. Laravelを導入する
1. Vite から Laravel Mix に戻す
1. Reactと各種ライブラリーを導入する


上記のセクションに応じてブランチ分けをしているので直前環境からすぐに作業を開始できます。

### 各セクションに対応してるブランチ名

1. 初期レポジトリ状態(feature/plane-repository)
1. Dockerセットアップ(feature/setup)
1. Laravelを導入する(feature/let-us-introduce-laravel)
1. ViteからLaravel Mixに戻す(feature/restore-vite-to-mix)
1. Reactと各種ライブラリーを導入する(react-library-introduction)


## システム構成
【システム構成】
* フレームワーク ： Laravel Framework 9.x.x
* データベース ： MYSQL 5.7.36
* DB管理ツール ： phpMyAdmin latest
* PHP ： PHP 8.0.x
* Nginx ： Nginx latest
* Node.js ： node 14.18-alpine

【ディレクトリ構成】
```
Laravel9-React-TestPJ（ルートディレクトリ）※ 任意の名前でOK
├── docker-compose.yml
├── docker 
│   ├── php 
│   │   ├── Dockerfile 
│   │   └── php.ini 
│   └── nginx 
│       └── default.conf 
├── phpMyAdmin
└── src 
    └── LaravelReactProject（Laravelのプロジェクトディレクトリ）※ 任意の名前でOK
```

## 前提条件
PCに下記がインストールと設定がされていること。

* Linux/Unix開発環境
   * Windows ： WSL2（Ubuntu）, Curl
   * Mac ： HomeBrew
* Docker, Docker-compose
* PHP
  * デフォルトでインストールされる7.x.xでOK（8.0以上推奨）
  * WSL2の場合は php-domライブラリ, php-mysqlライブラリ もインストールする
  ```
  # WindowsでWSL2の場合は下記をインストールしておく
  # インストールコマンド
  sudo apt install -y php php-dom php-curl php-mysql
  ```
* composer
* npm 

## 環境構築のルール
学習を進めるにあたって以下のルールを守ってください。

- 学習をする際には必ず自分のローカルレポジトリで **「自分用ブランチ」** を作って作業してください。
- リモートリポジトリには `push` や `merge` などはしないでください。
- リモートリポジトリに `push` してしまった場合は **「自分用ブランチ」** をリモートリポジトリから消してください。

```
# リモートリポジトリに push してしまった場合のブランチの消し方
git push origin --delete <自分用ブランチ名>
```

よろしくお願い致します。

## 環境構築（それぞれのブランチ環境から作業する場合）
ここで紹介している環境構築は、直前セクションのブランチから「自分用のブランチ」を作成する方法です。

例えば、「LaravelとReactをDockerで導入してみよう!」 の [Vite から Laravel Mix に戻す] を実施したい場合は、直前のセクションである 「Laravelを導入する」のブランチ（feature/let-us-introduce-laravel）にブランチを切り替えて、目的のセクションの自分用ブランチ（my-自分用ブランチ名）を作成することになります。

任意の作業フォルダ内で下記を実施してください。

1. GitHubよりプロジェクトをダウンロードする
```
$ git clone git@github.com:eguchi244/Laravel9-React-TestPJ.git
$ cd Laravel9-React-TestPJ
```
2. ブランチを「feature/直前セクションのブランチ名」に切り替える
```
# プレーンな環境から開始する場合はブランチ名を「feature/plane-repository」にしてください
$ git checkout feature/直前セクションのブランチ名
```
3. 自分用の作業ブランチを作成する
```
$ git checkout -b feature/my-自分用ブランチ名
```
4. 各種のセットアップをする  

【Laravelモジュールのセットアップ（Laravelインストール後のブランチを使う場合）】
```
# Dockerをビルドする
$ docker-compose up -d
# PHPコンテナにログインする
$ docker-compose exec php bash
$ cd LaravelReactProject
# Composerをインストールする（Venderフォルダを作成）
root@~# composer install
# .envをコピーする
root@~# cp .env.example .env
# キージェネレートする
root@~# php artisan key:generate
# PHPサーバーを立ち上げる
root@~# php artisan serve
```
【JSモジュールのセットアップ（Reactと各種ライブラリーを導入後のブランチを使う場合）】
```
$ docker-compose exec node /bin/sh
$ cd LaravelReactProject
# 各種loaderをインストールするために npm をビルドする
root@~# npm install && npm run dev
# インストールされたJSモジュールを全部消す
root@~# rm -rf node_modules
# インストールされたJSモジュールのバージョン情報を消す
root@~# rm -rf package-lock.json
# npmのキャッシュをクリアする
root@~# npm cache clear --force
# npm(jsモジュール)を再インストールして実行する
root@~# npm install && npm run dev
```

5. 「Laravel9とReactをDockerで導入してみよう!」に沿って作業を実施する  
終わったら下記に沿ってブランチを消してください。
```
# 自分用ブランチを消すためにコミットはしておいてください
$ git commit -m "commit message"
```
6. 現在の自分のブランチが「feature/my-自分用ブランチ名」であることを確認する
```
$ git branch
# ブランチを main に移動する
$ git checkout main
```
7. ブランチ「feature/my-自分用ブランチ名」を削除する
```
$ git branch -D feature/my-自分用ブランチ名
```
8. ブランチから「feature/my-自分用ブランチ名」が消えていることを確認する
```
$ git branch
```
9. 完了

## 環境構築（Dockerで環境構築をする場合）
ここで紹介している環境構築は、Dockerを使った環境構築する方法です。  
setup直前のブランチから「自分用のブランチ」を作成する方法に加えてDockerを使った環境構築をしています。

任意の作業フォルダ内で下記を実施してください。

1. GitHubよりプロジェクトをダウンロードする
```
$ git clone git@github.com:eguchi244/Laravel9-React-TestPJ.git
$ cd Laravel9-React-TestPJ
```
2. ブランチを「feature/setup」に切り替える
```
$ git checkout feature/setup
```
3. 自分用の作業ブランチを作成する
```
$ git checkout -b feature/my-自分用ブランチ名
```

4. Docker を起動してコンテナを作る
```
$ docker-compose up -d
```
5. PHPコンテナにログインする
```
$ docker-compose exec php bash
```
6. Laravelをインストールする
```
root@~# composer create-project "laravel/laravel=9.*" LaravelReactProject
```
7. インストールの確認をする
```
root@~# cd LaravelReactProject
root@~# php artisan --version
```
8. ブラウザでLaravelの表示を確認する  
ブラウザに [http://localhost/](http://localhost/) でアクセスして表示されればOKです。
9. 念の為に権限を与える
```
# PermissionDeniedエラーがでる場合の対処方法
root@~LaravelReactProject # chown www-data ./ -R
```
10. ブラウザでLaravelの表示を確認する  
再度、ブラウザに [http://localhost/](http://localhost/) でアクセスして表示されればOKです。
11. 「Laravel9とReactをDockerで導入してみよう!」で続きのセクションから学習を実施する  
終わったら下記のようにブランチを消してください。
```
# 自分用ブランチを消すためにコミットはしておいてください
$ git commit -m "commit message"
```
12. 現在の自分のブランチが「feature/my-自分用ブランチ名」であることを確認する
```
$ git branch
# ブランチを main に移動する
$ git checkout main
```
13. ブランチ「feature/my-自分用ブランチ名」を削除する
```
$ git branch -D feature/my-自分用ブランチ名
```
14. ブランチから「feature/my-任意のブランチ名」が消えていることを確認する
```
$ git branch
```
15. 完了

## 今後の作業について
Laravelの導入トレーニングである Zenn の記事に沿って作業を実施してください。  
[LaravelとReactをDockerで導入してみよう!]()