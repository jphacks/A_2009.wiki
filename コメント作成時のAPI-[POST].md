### エンドポイント
`/api/materials/:material__uuid/comments/`

例 : `/api/materials/tNY0w0GRlbfLvg58/comments/`

### リクエスト

```json
{
	"comment": {
		"text": "Postman",
		"number": 3
	}
}
```

### レスポンス

```json
{
    "comment": {
        "count": 0,
        "number": 3,
        "uuid": "VnhDrU8edqlJAABZ",
        "text": "Postman",
        "material_uuid": "tNY0w0GRlbfLvg58"
    }
}
```

- `number`は、資料のページ番号

- `count`は+1の数
