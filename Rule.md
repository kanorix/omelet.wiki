# 規則

## branch名

|ブランチ名|派生先|役割|例|
|:--:|:--:|:--:|:--:|
|`main`| - |公開するブランチ| - |
|`develop`|main|開発中の管理をするブランチ| - |
|`feature/#{issue番号}_{簡単な説明}`|develop|新規機能開発中に使うブランチ|`feature/#1_create_home_page`|

[参考](https://qiita.com/c6tower/items/fe2aa4ecb78bef69928f)

## commitメッセージ

```
[{commit-type}] {要約(日本語でOK)} 
[update] 検索機能の追加
```

|commit-type|どんなとき|
|:--:|:--:|
|`add`|ファイル追加|
|`update`|機能追加|
|`typo`|タイポ修正|
|`fix`|バグ修正|
|`remove`|ファイル削除|
|`wip`|作業中(推奨しない)|

