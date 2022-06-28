## 開発計画
[![](https://mermaid.ink/img/pako:eNplkUtLw0AQx7_KsucG0tR6yFGieLBQ0IuQy5psa6BNSrpFpfTQhEpV8IFYaPXgQaX2UA-CaF9-mE36OPUrOBsfVF32MMz_tzP7nyljwzEpVnGW2IzpNkLMYjmK0utpac1x89KStLpfYGjWOJk0e0GvHnZb80E96HfngyOBm4RRARKGtuFIqZSkabotpCI1mOXYaPpQDfov8HAyeuR-n3vv3Hvj3hOvdsPafXh8LeDxgwccpMZ3N9P2qYpIPIYUWVEkOSklII6bAuN-i_sD7r2GtXYwvARM-Y0lImz63Amvzma3tcl1F5jEn1J7gtFWwov2dNQDfem_vmjg07zIrG-lNlS08_O1ZUkWcVQPRgaSsiBBnPhTivud6IKFt3GvEXrNT1eHYiR-XUUG1CMZRt2oS1yO7GiOEQxvxvVz0BcaxGUgkkDgGM5T2IFlwibL4oWO2S7NUx2rEJo0Q0o5pmPdrgBaKoilrZoWc1ysZkiuSGOYlJizeWAbWGVuiX5DmkWyLsl_UZUPfRPaDA)](https://mermaid.live/edit#pako:eNplkUtLw0AQx7_KsucG0tR6yFGieLBQ0IuQy5psa6BNSrpFpfTQhEpV8IFYaPXgQaX2UA-CaF9-mE36OPUrOBsfVF32MMz_tzP7nyljwzEpVnGW2IzpNkLMYjmK0utpac1x89KStLpfYGjWOJk0e0GvHnZb80E96HfngyOBm4RRARKGtuFIqZSkabotpCI1mOXYaPpQDfov8HAyeuR-n3vv3Hvj3hOvdsPafXh8LeDxgwccpMZ3N9P2qYpIPIYUWVEkOSklII6bAuN-i_sD7r2GtXYwvARM-Y0lImz63Amvzma3tcl1F5jEn1J7gtFWwov2dNQDfem_vmjg07zIrG-lNlS08_O1ZUkWcVQPRgaSsiBBnPhTivud6IKFt3GvEXrNT1eHYiR-XUUG1CMZRt2oS1yO7GiOEQxvxvVz0BcaxGUgkkDgGM5T2IFlwibL4oWO2S7NUx2rEJo0Q0o5pmPdrgBaKoilrZoWc1ysZkiuSGOYlJizeWAbWGVuiX5DmkWyLsl_UZUPfRPaDA)

## 作業規約
* [事前準備](https://github.com/penguin-syan/PHP-Form-4-Expt/wiki/preparation)
* [開発の流れ](https://github.com/penguin-syan/PHP-Form-4-Expt/wiki/development-flow)

## コーディング規約
* [PHPコーディング規則](https://github.com/penguin-syan/PHP-Form-4-Expt/wiki/Coding-conventions-(PHP))
* [セクションへの対応](https://github.com/penguin-syan/PHP-Form-4-Expt/wiki/Deal-for-section)
* [コメント](https://github.com/penguin-syan/PHP-Form-4-Expt/wiki/Coding-conventions-(comment))


## Git・GitHub規約
* [Git・GitHubの使い方メモ](https://github.com/penguin-syan/PHP-Form-4-Expt/wiki/How-to-use-Git-&-GitHub)

```marmeid
gantt
  title PHP-Form-4-Expt 開発予定（仮）
  dateFormat YYYY-MM-DD

  section 要件定義・タスクの入力
  概要の検討: a1, 2022-05-31, 1d
  ページ全体: a2, 2022-05-31, 3d
  質問項目: a3, 2022-05-31, 1w
  DB周辺: a4, 2022-05-31, 1w

  section 開発
  HTML: b1, 2022-06-01, 2w
  PHP: b2, 2022-06-02, 3w

  section リリース準備
  テスト: c1, after b1, 10d
  Doc作成: c2, 2022-06-10, 15d
```