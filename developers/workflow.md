# 開発フロー

## Git Workflow

1. トピックブランチを立てて作業
2. Pull Request を master ブランチへ出す
  - 作業後でも作業途中でもOK
  - 作業途中なら _WIP_ や :construction: をつける
  - reviewer も設定しましょう
3. approve されたら、 git tag を `/v.*/` の形式でつけます (e.g. `v3.2.4`)
  - `docker-compose.prod.yml` における `czcdev/orderingsystem:X.Y.Z` の変更も忘れずに
4. Docker automated build が済んだら master へ merge します

