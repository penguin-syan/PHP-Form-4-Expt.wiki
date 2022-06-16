# 使い方
## 動作環境
|環境          |バージョン|
|--------------|---------|
|PHP           |^8.0.0|
|MySQL(MariaDB)|未定義|

## インストール手順
本ライブラリのインストール方法は2つあります．  
何れの場合も[Composer](https://getcomposer.org/)を使用しますので，未インストールの場合は予め[こちら](https://getcomposer.org/download/)からインストールしてください．
### 方法1：コマンドラインで追加する（推奨）
ライブラリを読み込むプログラムディレクトリ内にて以下のコマンドを実行する．

```sh
$ composer config repositories.penguin-syan/PHP-Form-4-Expt vcs https://github.com/penguin-syan/PHP-Form-4-Expt
$ composer require penguin-syan/PHP-Form-4-Expt
```
※`File "./composer.json" cannot be found in the current directory`とエラーが表示される場合は，`composer.json`を作成し以下の内容を記述する
```json
{
}
```

### 方法2：composer.jsonを直接記述する

1. 本ライブラリを使用するプロジェクトディレクトリに`composer.json`ファイルを作成し，以下の内容を記述する
1. ターミナルにてプロジェクトディレクトリを開き，コマンド`composer install`を実行する
1. インストールに成功した場合，`vendor/`ディレクトリが作成される

* ライブラリをアップデートする場合は，ターミナルにて`プロジェクトディレクトリ`を開き，コマンド`composer upgrade`を実行する．

```json:composer.json
{
  "repositories": [
    {
      "type": "vcs",
      "url": "https://github.com/penguin-syan/PHP-Form-4-Expt.git"
    }
  ],

  "require": {
    "penguin_syan/php-form-4-expt": "1.*"
  }
}
```