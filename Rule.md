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
[{prefix}] {要約(日本語でOK)}
```

|prefix|どんなとき|例|
|:--:|:--:|:--:|
|`create`|新規の機能__追加__|`[create] 検索機能の追加`|
|`update`|既存の機能__修正__|`[update] 検索時にソートできるように修正`|
|`typo`|タイポ修正|`[typo] saerch -> search`|
|`fix`|バグ修正|`[fix] 検索時に削除済みも出てくるバグの修正`|
|`test`|テスト追加・修正|`[test] 検索機能のテスト`|
|`refactor`|リファクタリング|`[refactor] 検索ロジックのリファクタリング`|
|`remove`|削除|`[remove] Utilの削除`|
|`wip`|作業中(推奨しない)||

