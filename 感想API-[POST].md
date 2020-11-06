### エンドポイント

QR : `/api/materials/：material_uuid/impressions`

例 : `/api/materials/tNY0w0GRlbfLvg58/impressions`



### リクエスト

```json
{
	"impression": {
		"value": "good"
	}
}
```

### レスポンス

```json
{
    "id": 4,
    "material_id": 1,
    "value": "good",
    "created_at": "2020-11-05T17:52:33.142+09:00",
    "updated_at": "2020-11-05T17:52:33.142+09:00"
}
```

Valueのenum
- `good` (とても勉強になった)
- `know_more` (もっと知りたい)
- `interseting` (面白かった)