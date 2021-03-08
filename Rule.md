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
[{prefix}] #{issue番号} {要約(日本語でOK)}
```

|prefix|どんなとき|例|
|:--:|:--:|:--|
|`create`|新規の機能**追加**|`[create] #21 検索機能の追加`|
|`update`|既存の機能**修正**|`[update] #21 検索時にソートできるように修正`|
|`typo`|タイポ修正|`[typo] #21 saerch -> search`|
|`fix`|バグ修正|`[fix] #21 検索時に削除済みも出てくるバグの修正`|
|`test`|テスト追加・修正|`[test] #21 検索機能のテスト`|
|`refactor`|リファクタリング|`[refactor] #21 検索ロジックのリファクタリング`|
|`remove`|削除|`[remove] #21 Utilの削除`|
|`wip`|作業中(推奨しない)||

