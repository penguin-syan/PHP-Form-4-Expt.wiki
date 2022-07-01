# セクションへの対応
本ライブラリにて実装可能な各アンケート項目をまとめるセクション機能（`random_section`や`group_section`）の実装にあたり，  
各関数には専用の関数を作成する必要がある．  

以下の規約に基づき，専用の関数を作成すること．

## section用関数の作成規約
### ファイル名
クラス名と同一にする  
例えば，クラス名が`HogeHoge`なら，ファイル名は`HogeHoge.php`となる

### クラス
[PHPコーディング規約](https://github.com/penguin-syan/PHP-Form-4-Expt/wiki/Coding-conventions-(PHP))記載の開発規約に基づき，  
ライブラリ利用者が呼び出す関数をクラス内に収納する．

### 専用関数の作成規約
* 関数名は`<関数名>_array`とすること．
* 引数は元の関数と同一である．
* 戻り値は配列とし，[`元の関数名`, `引数1`, `引数2`, ... , `引数n`]とすること．
```php
// 例：hoge_hogeという関数を作成する場合を想定する

// クラス名は関数名をパスカルケースに変換したものを利用する
class HogeHoge{
  // hoge_hogeという関数を作成
  // この関数にはそれぞれint, string, string型の3つの引数があるとする
  public static function hoge_hoge(int $arg_1, string $arg_2, string $arg_3){...}

  // section用の関数を作成する
  // 命名規則に基づき，関数名は<関数名>_arrayとする
  // 引数は元の関数hoge_hoge()と型・数・順序など全て同一とする
  public static function hoge_hoge_array(int $arg_1, string $arg_2, string $arg_3){
    // 戻り値は配列とする
    // 配列の中身は一番初めを関数名，以降を受け取った引数とする
    return ['hogehoge', $arg_1, $arg_2, $arg_3];
  }
}

```