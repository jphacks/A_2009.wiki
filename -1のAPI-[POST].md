### エンドポイント
`/api/materials/:material__uuid/comments/:comment__uuid/plus`

例 : `/api/materials/tNY0w0GRlbfLvg58/comments/zNGqdnrOg7bmyy0J/plus`


### リクエスト(body)

```json
{
	"comment": {
		"plus": true,
		"number": 1
	}
}
```

### レスポンス

```json
{
    "comment": {
        "count": 2,
        "number": 1,
        "uuid": "zNGqdnrOg7bmyy0J",
        "text": "コメントテスト",
        "material_uuid": "tNY0w0GRlbfLvg58"
    }
}
```