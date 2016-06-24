67ページの「メモリDBに変更する」において、追加で以下のファイルを修正してください。

ファイル名: `server/datasources.json`

変更前
```
{
  "db": {
    "name": "db",
    "connector": "memory"
  },
  "mysqlDs": {
    "name": "mysqlDs",
    "connector": "mysql"
  }
}
```

変更後
```
{
  "db": {
    "name": "db",
    "connector": "memory"
  }
}
```