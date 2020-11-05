### ※注意事項
QRコードの読み取った時も同じエンドポイントになります。
<br>
(QRコード読み取りの時には、こちら側で`material__uuid`を入力しておくので、問題ありません。)

### エンドポイント
`/api/materials/:material__uuid(変数)/comments`

### リクエスト(body)

特になし

### レスポンス

```json
{
    "material": {
        "url": "https://a-2009-jphacks--2020-s3.s3.amazonaws.com/uploads/material/1__tNY0w0GRlbfLvg58__url/JPHACKS__Vele.pdf",
        "author": "テスト作者",
        "title": "テスト",
        "uuid": "tNY0w0GRlbfLvg58"
    },
    "comments": [
        {
            "count": 2,
            "number": 1,
            "uuid": "zNGqdnrOg7bmyy0J",
            "text": "コメントテスト",
            "material_uuid": "tNY0w0GRlbfLvg58"
        },
        {
            "count": 0,
            "number": 1,
            "uuid": "pVNt23kwZby4QBxk",
            "text": "コメントテスト",
            "material_uuid": "tNY0w0GRlbfLvg58"
        }
    ]
}
```