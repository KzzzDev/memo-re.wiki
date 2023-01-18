# 【バック視点】DRF ドキュメント

最終更新日：2023/01/18

# エンドポイントの一覧

|  | エンドポイント名 | HTML メソッド | リクエスト URL：/api/vi/ 以下 |
| --- | --- | --- | --- |
| ユーザ機能 | Authorization の発行<br>ユーザ登録<br>ユーザの登録情報の確認<br>ユーザの登録情報の確認<br>ユーザの登録情報の更新<br>ユーザのアカウントの削除 | POST<br>POST<br>GET（詳細）<br>PATCH<br>DELETE | `auth/jwt/create/`<br>`auth/users/`<br>`auth/users/me/`<br>`auth/users/me/`<br>`auth/users/me/` |
| フレンド機能 | フレンドリストを取得<br>フレンド申請<br>フレンド削除<br>フレンド申請中のユーザを一覧取得<br>他のユーザからのフレンド申請を一覧取得<br>フレンド申請内容の更新 | GET（一覧）<br>POST<br>DELETE<br>GET（一覧）<br>GET（一覧）<br>PATCH | `friends/list/`<br>`friends`<br>`friends/{user_to}`<br>`friends/request`<br>`friends/apply/`<br>`friends/apply/{user_from}/` |
| ブレイン機能 | ノート一覧を取得<br>ノートを作成<br>ノートの詳細を確認<br>ノートを更新<br>ノートを削除<br>他ユーザのノート一覧を取得<br>承認済みのノート共有申請の一覧を取得<br>ノート共有の申請<br>申請中のノート共有の一覧を取得<br>フレンドからのノート共有申請の一覧を取得<br>ノート共有申請の更新<br>ノート共有申請の取消 | GET（一覧）<br>POST<br>GET（詳細）<br>PATCH<br>DELETE<br>GET（一覧）<br>GET（一覧）<br>POST<br>GET（一覧）<br>GET（一覧）<br>PATCH<br>DELETE | `brains/`<br>`brains/`<br>`brains/{id}/`<br>`brains/{id}/`<br>`brains/{id}/`<br>`brains/friends/{id}`<br>`brains/share/`<br>`brains/share/`<br>`brains/share/request/`<br>`brains/share/request/answer/`<br>`brains/share/{note}/{user_to}/`<br>`brains/share/{note}{user_to}/` |
| 検索機能 | ユーザ検索 | GET（一覧） | `search/` |
---

# ユーザ機能

## Authorization の発行

jwtAuth でアクセスするapiKey を発行するエンドポイント。

まず、このエンドポイントから認証に使うapiKey を取得する必要がある。

ここでは、メールアドレスとパスワードを使ってAuthorization を発行するので、入力された情報が正しいかどうか確認できる。

### Request（POST）

**Parameters**

なし

**Request URL**

```bash
http://localhost:8000/api/v1/auth/jwt/create/
```

**Request body**

```bash
{
  "email": "yoshida@monkey.com",
  "password": "ukkiisaru"
}
```

**Curl**

```bash
curl -X 'POST' \
  'http://localhost:8000/api/v1/auth/jwt/create/' \
  -H 'accept: application/json' \
  -H 'Content-Type: application/json' \
  -H 'X-CSRFTOKEN: 2gv6ntkWZTBGBam7Ua97iGPJjYBZI0b1c9VpghPmIWdaXGRssdTXCMQrlD6Bf5Mx' \
  -d '{
  "email": "yoshida@monkey.com",
  "password": "ukkiisaru"
}'
```

### Response

**Server response**

**Code : 200**

**Response body**

```bash
{
  "refresh": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJ0b2tlbl90eXBlIjoicmVmcmVzaCIsImV4cCI6MTY3MzUyODM3NSwianRpIjoiMzA4OGI1M2I0YTU1NDE0ZGE5ZmNhYzdhOWIzOTA2ZDIiLCJ1c2VyX2lkIjozfQ.DxL98FvQlbQ6kllC8QgLGOFEd8hvbIFqynae8U8yWRc",
  "access": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJ0b2tlbl90eXBlIjoiYWNjZXNzIiwiZXhwIjoxNjczMjcyNzc1LCJqdGkiOiI2MTkxMTU4ODNiNDU0MTA2YjFjNmMwMjkwZDdiMjAzMCIsInVzZXJfaWQiOjN9.PNOq9UPLzEee45ZfNtlo2m7KE8lppppZE0Xta3Bgkds"
}
```

**Code: 401**

- Request された情報が照会できない場合
    
    **Response body**
    
    ```bash
    {
      "detail": "No active account found with the given credentials"
    }
    ```
    

[*エンドポイントの一覧へ*](https://www.notion.so/DRF-3c466d3c90d6481287bcc09ce1f296aa)

---

## ユーザ登録

ユーザの登録に使用するエンドポイント。

### Request（POST）

**Parameters**

なし

**Request URL**

```bash
http://localhost:8000/api/v1/auth/users/
```

**Request body**

```bash
{
  "password": "ukkiisaru",
  "username": "monky-D-mituki",
  "email": "yoshida@monkey.com"
}
```

**Curl**

```bash
curl -X 'POST' \
  'http://localhost:8000/api/v1/auth/users/' \
  -H 'accept: application/json' \
  -H 'Content-Type: application/json' \
  -H 'X-CSRFTOKEN: 2gv6ntkWZTBGBam7Ua97iGPJjYBZI0b1c9VpghPmIWdaXGRssdTXCMQrlD6Bf5Mx' \
  -d '{
  "password": "ukkiisaru",
  "username": "monky-D-mituki",
  "email": "yoshida@monkey.com"
}'
```

### Response

**Server response**

**Code : 201**

**Response body**

なし

**Code: 400**

- 既に同じメールアドレスが登録されている場合
    
    **Response body**
    
    ```bash
    {
      "email": [
        "この メールアドレス を持った カスタムユーザー が既に存在します。"
      ]
    }
    ```
    
- パスワードが短すぎる場合
    
    **Response body**
    
    ```bash
    {
      "password": [
        "このパスワードは短すぎます。最低 8 文字以上必要です。"
      ]
    }
    ```
    
- パスワードがメールアドレスと似てる場合
    
    **Response body**
    
    ```bash
    {
      "password": [
        "このパスワードは メールアドレス と似すぎています。"
      ]
    }
    ```
    
- 複数問題がある場合
    
    **Response body**
    
    ```bash
    {
      "password": [
        "このパスワードは ユーザ名 と似すぎています。",
        "このパスワードは短すぎます。最低 8 文字以上必要です。"
      ]
    }
    ```
    

[*エンドポイントの一覧へ*](https://www.notion.so/DRF-3c466d3c90d6481287bcc09ce1f296aa)

---

## ユーザの登録情報の確認

ユーザが登録したアカウント情報を取得するエンドポイント。

***jwt のapiKey が必須。***

### Request（GET）

**Parameters**

なし

**Request URL**

```bash
http://localhost:8000/api/v1/auth/users/me/
```

**Request body**

なし（GET なので）

**Curl**

```bash
curl -X 'GET' \
  'http://localhost:8000/api/v1/auth/users/me/' \
  -H 'accept: application/json' \
  -H 'Authorization: JWT eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJ0b2tlbl90eXBlIjoiYWNjZXNzIiwiZXhwIjoxNjczMjc3MzYxLCJqdGkiOiI2YjQzMmYyYjRlMTE0NzAyOTk4MWE5NDE3M2M3NTI4MCIsInVzZXJfaWQiOjR9.2OIaqrW071XKRGT83sj6BALp0QyG0ZCxncMNFpycN94'
```

### Response

**Server response**

**Code : 200**

**Response body**

```bash
{
  "id": 3,
  "username": "kimti",
  "icon_uri": "http://localhost:8000/media/icon/default.jpg",
  "email": "kim@example.com",
  "tag": "string"
}
```

**Code: 401**

- JWT apiKey の期限が切れている場合
    
    **Response body**
    
    ```bash
    {
      "detail": "Given token not valid for any token type",
      "code": "token_not_valid",
      "messages": [
        {
          "token_class": "AccessToken",
          "token_type": "access",
          "message": "Token is invalid or expired"
        }
      ]
    }
    ```
    

[*エンドポイントの一覧へ*](https://www.notion.so/DRF-3c466d3c90d6481287bcc09ce1f296aa)

---

## ユーザの登録情報の更新

ユーザが登録したアカウント情報を変更するエンドポイント。

変更できるのは、”username”・”icon_uri”・”tag”。

***jwt のapiKey が必須。***

### Request（PATCH）

**Parameters**

なし

**Request URL**

```bash
http://localhost:8000/api/v1/auth/users/me/
```

**Request body**

```bash
{
  "username": "kim",
  "icon_uri": "http://localhost:8000/media/icon/default.jpg",
  "tag": "string"
}
```

PATCHなので更新する項目以外は省略可能です。

**Curl**

```bash
curl -X 'PATCH' \
  'http://localhost:8000/api/v1/auth/users/me/' \
  -H 'accept: application/json' \
  -H 'Authorization: JWT eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJ0b2tlbl90eXBlIjoiYWNjZXNzIiwiZXhwIjoxNjczNzg4OTMzLCJqdGkiOiJmOTZkMWZlYjFjNDE0NWVjYjRlMWRiZTU2NzRhZTFiOSIsInVzZXJfaWQiOjN9.RwKQ343HSyilbQBRkj7qtHkwN5aetPBFZD1TzENI3fs' \
  -H 'Content-Type: application/json' \
  -H 'X-CSRFTOKEN: 9lFJdki9izLTAMpCYbngUDOjO2IuYbcmqAhGkgAzigd0pdchTiB4l7CNtpUBalUf' \
  -d '{
  "username": "kim",
  "tag": "キムチ"
}'
```

### Response

**Server response**

**Code : 200**

**Response body**

```bash
{
  "id": 3,
  "username": "kim",
  "icon_uri": "http://localhost:8000/media/icon/default.jpg",
  "email": "kim@example.com",
  "tag": "キムチ"
}
```

**Code: 400**

- 引数が間違っている場合
    
    **Response body**
    
    ```bash
    {
      "icon_uri": [
        "添付されたデータはファイルではありません。フォームのエンコーディングタイプを確認してください。"
      ]
    }
    ```
    

**Code: 401**

- JWT apiKey の期限が切れている場合
    
    **Response body**
    
    ```bash
    {
      "detail": "Given token not valid for any token type",
      "code": "token_not_valid",
      "messages": [
        {
          "token_class": "AccessToken",
          "token_type": "access",
          "message": "Token is invalid or expired"
        }
      ]
    }
    ```
    

[*エンドポイントの一覧へ*](https://www.notion.so/DRF-3c466d3c90d6481287bcc09ce1f296aa)

---

## ユーザのアカウントの削除

アカウントの削除に使用するエンドポイント。

***jwt のapiKey が必須。***

### Request（DELETE）

**Parameters**

なし

**Request URL**

```bash
http://localhost:8000/api/v1/auth/users/me/
```

**Request body**

なし

### Response

**Server response**

**Code : 204**

なし

**Code: 401**

- JWT apiKey の期限が切れている場合
    
    **Response body**
    
    ```bash
    {
      "detail": "Given token not valid for any token type",
      "code": "token_not_valid",
      "messages": [
        {
          "token_class": "AccessToken",
          "token_type": "access",
          "message": "Token is invalid or expired"
        }
      ]
    }
    ```
    

[*エンドポイントの一覧へ*](https://www.notion.so/DRF-3c466d3c90d6481287bcc09ce1f296aa)

---

# フレンド機能

## フレンドリストを取得

ユーザのフレンドリストを取得するエンドポイント。

以下の条件のものを一覧取得。

- ログインユーザのフレンドのユーザ情報
- `“apply”: true`

***jwt のapiKey が必須。***

### Request（GET）

**Parameters**

なし

**Request URL**

```bash
http://localhost:8000/api/v1/friends/list/
```

**Request body**

なし

**Curl**

```bash
curl -X 'GET' \
  'http://localhost:8000/api/v1/friends/list/' \
  -H 'accept: application/json' \
  -H 'Authorization: JWT eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJ0b2tlbl90eXBlIjoiYWNjZXNzIiwiZXhwIjoxNjczODk2NDYwLCJqdGkiOiI2YTUzYzJjODhlMjE0ZTdkYjQ2MmYzZWUxODExNGIwZCIsInVzZXJfaWQiOjJ9.YN3RgvjYWs2iXQIzc_RvmuLTaGr1hCXAge4Sj7rS8_4'
```

### Response

**Server response**

**Code : 200**

**Response body**

```bash
[
  {
    "id": 1,
    "username": "adminname",
    "icon_uri": "http://localhost:8000/media/icon/default.png",
    "email": "admin@sal.com",
    "tag": null
  },
  {
    "id": 3,
    "username": "string",
    "icon_uri": "http://localhost:8000/media/icon/default.png",
    "email": "user@example.com",
    "tag": null
  },
  {
    "id": 4,
    "username": "yoshida",
    "icon_uri": "http://localhost:8000/media/icon/default.png",
    "email": "yoshida@example.com",
    "tag": null
  }
]
```

**Code: 401**

- JWT apiKey の期限が切れている場合
    
    **Response body**
    
    ```bash
    {
      "detail": "Given token not valid for any token type",
      "code": "token_not_valid",
      "messages": [
        {
          "token_class": "AccessToken",
          "token_type": "access",
          "message": "Token is invalid or expired"
        }
      ]
    }
    ```
    

[*エンドポイントの一覧へ*](https://www.notion.so/DRF-3c466d3c90d6481287bcc09ce1f296aa)

---

## フレンド申請

フレンド申請を登録するエンドポイント。

***jwt のapiKey が必須。***

### Request（POST）

**Parameters**

なし

**Request URL**

```bash
http://localhost:8000/api/v1/friends/
```

**Request body**

```bash
{
  "user_to": 4
}
```

**Curl**

```bash
curl -X 'POST' \
  'http://localhost:8000/api/v1/friends/' \
  -H 'accept: application/json' \
  -H 'Authorization: JWT eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJ0b2tlbl90eXBlIjoiYWNjZXNzIiwiZXhwIjoxNjczODk2NDYwLCJqdGkiOiI2YTUzYzJjODhlMjE0ZTdkYjQ2MmYzZWUxODExNGIwZCIsInVzZXJfaWQiOjJ9.YN3RgvjYWs2iXQIzc_RvmuLTaGr1hCXAge4Sj7rS8_4' \
  -H 'Content-Type: application/json' \
  -H 'X-CSRFTOKEN: BN9wIjtVQOetrmDzGaZVDTvh5PrybkmMPhJx03aFjH0tDlV7nmY7x63ijjBdJ5ih' \
  -d '{
  "user_to": 4
}'
```

### Response

**Server response**

**Code : 201**

**Response body**

```bash
{
  "id": 4,
  "notified": true,
  "apply": false,
  "rejection": false,
  "register_at": "2023-01-17T03:24:38.590301+09:00",
  "user_from": 2,
  "user_to": 4
}
```

**Code: 500**

- 既に同じユーザに申請登録がされている場合
    
    **Response body**
    
    ```bash
    Error: Internal Server Error
    ・・・
    ```
    

**Code: 400**

- 引数が間違っている場合
    
    **Response body**
    
    ```bash
    {
      "user_to": [
        "主キー \"6\" は不正です - データが存在しません。"
      ]
    }
    ```
    

**Code: 401**

- JWT apiKey の期限が切れている場合
    
    **Response body**
    
    ```bash
    {
      "detail": "Given token not valid for any token type",
      "code": "token_not_valid",
      "messages": [
        {
          "token_class": "AccessToken",
          "token_type": "access",
          "message": "Token is invalid or expired"
        }
      ]
    }
    ```
    

[*エンドポイントの一覧へ*](https://www.notion.so/DRF-3c466d3c90d6481287bcc09ce1f296aa)

---

## フレンド削除

登録済みのフレンドを削除＆フレンド申請を削除するエンドポイント。

***jwt のapiKey が必須。***

### Request（DELETE）

**Parameters**

user_to （integer）: 削除対象のユーザID

**Request URL**

```bash
http://localhost:8000/api/v1/friends/{user_to}/
```

**Request body**

なし

**Curl**

```bash
curl -X 'DELETE' \
  'http://localhost:8000/api/v1/friends/1/' \
  -H 'accept: */*' \
  -H 'Authorization: JWT eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJ0b2tlbl90eXBlIjoiYWNjZXNzIiwiZXhwIjoxNjczNjI5OTgzLCJqdGkiOiJjZjAyYWVkNGFiNmY0NWIwOTgwZWQ3OTMyMTUxNTlmNSIsInVzZXJfaWQiOjJ9.Y0Qr7wbtzhATZPCfluBjEC_37GPdTVXX_kZgn4A5Rhk' \
  -H 'X-CSRFTOKEN: OwW6lYx5gjD2IZpiEx8IpjSSzwRkjw0PBYL6qSrN1wknpx1s2IU5VKDeDJndX7nt'
```

### Response

**Server response**

**Code : 204**

**Response body**

なし

**Code: 500**

- 既に同じユーザに申請登録がされている場合
    
    **Response body**
    
    ```bash
    Error: Internal Server Error
    ・・・
    ```
    

**Code: 404**

- 渡された”user_to”が存在しないとき
    
    **Response body**
    
    ```bash
    {
      "detail": "見つかりませんでした。"
    }
    ```
    

**Code: 401**

- JWT apiKey の期限が切れている場合
    
    **Response body**
    
    ```bash
    {
      "detail": "Given token not valid for any token type",
      "code": "token_not_valid",
      "messages": [
        {
          "token_class": "AccessToken",
          "token_type": "access",
          "message": "Token is invalid or expired"
        }
      ]
    }
    ```
    

[*エンドポイントの一覧へ*](https://www.notion.so/DRF-3c466d3c90d6481287bcc09ce1f296aa)

---

## フレンド申請中のユーザを一覧取得

ログインユーザが申請中のユーザを一覧取得するエンドポイント。

以下の条件のものを一覧取得。

- ログインユーザのIDと”user_from”が同じ
- `“apply”: false`
- `“rejection”: false`

***jwt のapiKey が必須。***

### Request（GET）

**Parameters**

なし

**Request URL**

```bash
http://localhost:8000/api/v1/friends/request/
```

**Request body**

なし

**Curl**

```bash
curl -X 'GET' \
  'http://localhost:8000/api/v1/friends/request/' \
  -H 'accept: application/json' \
  -H 'Authorization: JWT eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJ0b2tlbl90eXBlIjoiYWNjZXNzIiwiZXhwIjoxNjczNjgzMTcwLCJqdGkiOiI4YTI1MGYyYTU0ZmE0NWI0ODhkNDgzZWQ4OTc2NGIxNiIsInVzZXJfaWQiOjJ9.ZhWO0gRf8JdPIGaONPyBgtIJvYVARNqzoY7UX8PymY4'
```

### Response

**Server response**

**Code : 200**

**Response body**

```bash
[
  {
    "id": 2,
    "notified": true,
    "apply": false,
    "rejection": false,
    "register_at": "2023-01-14T01:27:02.072185+09:00",
    "user_from": 2,
    "user_to": 3
  },
  {
    "id": 6,
    "notified": true,
    "apply": false,
    "rejection": false,
    "register_at": "2023-01-14T16:18:57.233284+09:00",
    "user_from": 2,
    "user_to": 6
  }
]
```

**Code: 401**

- JWT apiKey の期限が切れている場合
    
    **Response body**
    
    ```bash
    {
      "detail": "Given token not valid for any token type",
      "code": "token_not_valid",
      "messages": [
        {
          "token_class": "AccessToken",
          "token_type": "access",
          "message": "Token is invalid or expired"
        }
      ]
    }
    ```
    

[*エンドポイントの一覧へ*](https://www.notion.so/DRF-3c466d3c90d6481287bcc09ce1f296aa)

---

## 他のユーザからのフレンド申請を一覧取得

ログインユーザが受けたフレンド申請を一覧取得するエンドポイント。

以下の条件のものを一覧取得。

- ログインユーザのIDと”user_to”が同じ
- `“apply”: false`
- `“rejection”: false`

***jwt のapiKey が必須。***

### Request（GET）

**Parameters**

なし

**Request URL**

```bash
http://localhost:8000/api/v1/friends/apply/
```

**Request body**

なし

**Curl**

```bash
curl -X 'GET' \
  'http://localhost:8000/api/v1/friends/apply/' \
  -H 'accept: application/json' \
  -H 'Authorization: JWT eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJ0b2tlbl90eXBlIjoiYWNjZXNzIiwiZXhwIjoxNjczNjgzMTcwLCJqdGkiOiI4YTI1MGYyYTU0ZmE0NWI0ODhkNDgzZWQ4OTc2NGIxNiIsInVzZXJfaWQiOjJ9.ZhWO0gRf8JdPIGaONPyBgtIJvYVARNqzoY7UX8PymY4'
```

### Response

**Server response**

**Code : 200**

**Response body**

```bash
[
  {
    "id": 5,
    "notified": true,
    "apply": false,
    "rejection": false,
    "register_at": "2023-01-14T02:10:34+09:00",
    "user_from": 4,
    "user_to": 2
  },
  {
    "id": 7,
    "notified": true,
    "apply": false,
    "rejection": false,
    "register_at": "2023-01-14T16:31:39+09:00",
    "user_from": 5,
    "user_to": 2
  }
]
```

**Code: 401**

- JWT apiKey の期限が切れている場合
    
    **Response body**
    
    ```bash
    {
      "detail": "Given token not valid for any token type",
      "code": "token_not_valid",
      "messages": [
        {
          "token_class": "AccessToken",
          "token_type": "access",
          "message": "Token is invalid or expired"
        }
      ]
    }
    ```
    

[*エンドポイントの一覧へ*](https://www.notion.so/DRF-3c466d3c90d6481287bcc09ce1f296aa)

---

## フレンド申請内容の更新

登録済みのフレンド申請の内容（ステータスフラグ）の更新をするエンドポイント。

***jwt のapiKey が必須。***

### Request（PATCH）

**Parameters**

user_from （integer）: 更新対象のユーザID

**Request URL**

```bash
http://localhost:8000/api/v1/friends/apply/{user_from}/
```

**Request body**

```json
{
  "notified": true,    # 通知フラグ。通知を消す場合は"false"
  "apply": false,      # 承認フラグ。フレンド申請を承認する場合は"true"
  "rejection": false   # 拒否フラグ。フレンド申請を拒否する場合は"true"
}
```

デフォルトでは下のようになっています。PATCHなので更新する項目以外は省略可能です。

```json
"notified": true,
"apply": false,
"rejection": false
```

**Curl**

```bash
curl -X 'PATCH' \
  'http://localhost:8000/api/v1/friends/apply/4/' \
  -H 'accept: application/json' \
  -H 'Authorization: JWT eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJ0b2tlbl90eXBlIjoiYWNjZXNzIiwiZXhwIjoxNjczNjMzNjc5LCJqdGkiOiJkZDY3MTJhMTVkYWY0NjBmOTAyZDNjNDg4YWM3Mzc2MyIsInVzZXJfaWQiOjJ9.3lg8f8TI8ULbbeDszOEd02jwoJynNHbmo5Sqo0EIFA4' \
  -H 'Content-Type: application/json' \
  -H 'X-CSRFTOKEN: OwW6lYx5gjD2IZpiEx8IpjSSzwRkjw0PBYL6qSrN1wknpx1s2IU5VKDeDJndX7nt' \
  -d '{
  "notified": true,
  "apply": false,
  "rejection": false
}'
```

### Response

**Server response**

**Code : 200**

**Response body**

```json
{
  "id": 5,
  "notified": true,
  "apply": false,
  "rejection": false,
  "register_at": "2023-01-14T02:10:34+09:00",
  "user_from": 4,
  "user_to": 2
}
```

**Code: 404**

- 渡された”user_from”が存在しないとき
    
    **Response body**
    
    ```bash
    {
      "detail": "見つかりませんでした。"
    }
    ```
    

**Code: 401**

- JWT apiKey の期限が切れている場合
    
    **Response body**
    
    ```bash
    {
      "detail": "Given token not valid for any token type",
      "code": "token_not_valid",
      "messages": [
        {
          "token_class": "AccessToken",
          "token_type": "access",
          "message": "Token is invalid or expired"
        }
      ]
    }
    ```
    

[*エンドポイントの一覧へ*](https://www.notion.so/DRF-3c466d3c90d6481287bcc09ce1f296aa)

---

# ブレイン機能

## ノート一覧を取得

ユーザが登録したノート一覧を取得するエンドポイント。

***jwt のapiKey が必須。***

### Request（GET）

**Parameters**

なし

**Request URL**

```bash
http://localhost:8000/api/v1/brains/
```

**Request body**

なし

**Curl**

```bash
curl -X 'GET' \
  'http://localhost:8000/api/v1/brains/' \
  -H 'accept: application/json' \
  -H 'Authorization: JWT eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJ0b2tlbl90eXBlIjoiYWNjZXNzIiwiZXhwIjoxNjczNjgzMTcwLCJqdGkiOiI4YTI1MGYyYTU0ZmE0NWI0ODhkNDgzZWQ4OTc2NGIxNiIsInVzZXJfaWQiOjJ9.ZhWO0gRf8JdPIGaONPyBgtIJvYVARNqzoY7UX8PymY4'
```

### Response

**Server response**

**Code : 200**

**Response body**

```bash
[
  {
    "id": 1,
    "author": 2,
    "user": 2,
    "title": "バナナを食べるヨシダ",
    "keyword": "バナナ,鳥取",
    "text_uri": "string",
    "image_uri": "string",
    "created_at": "2023-01-14T02:30:25.576427+09:00",
    "updated_at": "2023-01-14T02:30:25.576835+09:00",
    "is_public": true
  },
  {
    "id": 2,
    "author": 2,
    "user": 2,
    "title": "バナナを食べるヨシダ",
    "keyword": "バナナ,鳥取",
    "text_uri": "string",
    "image_uri": "string",
    "created_at": "2023-01-14T02:32:03.165640+09:00",
    "updated_at": "2023-01-14T02:32:03.166054+09:00",
    "is_public": true
  },
  {
    "id": 3,
    "author": 2,
    "user": 2,
    "title": "string",
    "keyword": "string",
    "text_uri": "string",
    "image_uri": "string",
    "created_at": "2023-01-14T15:20:36.977092+09:00",
    "updated_at": "2023-01-14T15:20:36.977660+09:00",
    "is_public": true
  }
]
```

**Code: 401**

- JWT apiKey の期限が切れている場合
    
    **Response body**
    
    ```bash
    {
      "detail": "Given token not valid for any token type",
      "code": "token_not_valid",
      "messages": [
        {
          "token_class": "AccessToken",
          "token_type": "access",
          "message": "Token is invalid or expired"
        }
      ]
    }
    ```
    

[*エンドポイントの一覧へ*](https://www.notion.so/DRF-3c466d3c90d6481287bcc09ce1f296aa)

---

## ノートを作成

ノートを作成するエンドポイント。

***jwt のapiKey が必須。***

### Request（POST）

**Parameters**

なし

**Request URL**

```bash
http://localhost:8000/api/v1/brains/
```

**Request body**

```bash
{
  "title": "バナナを食べるヨシダ",
  "keyword": "バナナ,鳥取",
  "text_uri": "string",
  "image_uri": "string",
  "is_public": true
}
```

**Curl**

```bash
curl -X 'POST' \
  'http://localhost:8000/api/v1/brains/' \
  -H 'accept: application/json' \
  -H 'Authorization: JWT eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJ0b2tlbl90eXBlIjoiYWNjZXNzIiwiZXhwIjoxNjczNjMzNjc5LCJqdGkiOiJkZDY3MTJhMTVkYWY0NjBmOTAyZDNjNDg4YWM3Mzc2MyIsInVzZXJfaWQiOjJ9.3lg8f8TI8ULbbeDszOEd02jwoJynNHbmo5Sqo0EIFA4' \
  -H 'Content-Type: application/json' \
  -H 'X-CSRFTOKEN: OwW6lYx5gjD2IZpiEx8IpjSSzwRkjw0PBYL6qSrN1wknpx1s2IU5VKDeDJndX7nt' \
  -d '{
  "title": "バナナを食べるヨシダ",
  "keyword": "バナナ,鳥取",
  "text_uri": "string",
  "image_uri": "string",
  "is_public": true
}'
```

### Response

**Server response**

**Code : 201**

**Response body**

```bash
{
  "id": 1,
  "author": 2,
  "user": 2,
  "title": "バナナを食べるヨシダ",
  "keyword": "バナナ,鳥取",
  "text_uri": "string",
  "image_uri": "string",
  "created_at": "2023-01-14T02:30:25.576427+09:00",
  "updated_at": "2023-01-14T02:30:25.576835+09:00",
  "is_public": true
}
```

**Code: 400**

- 入力された値が不正な場合
    
    **Response body**
    
    ```bash
    {
      "title": [
        "この項目が255文字より長くならないようにしてください。"
      ]
    }
    ```
    

**Code: 401**

- JWT apiKey の期限が切れている場合
    
    **Response body**
    
    ```bash
    {
      "detail": "Given token not valid for any token type",
      "code": "token_not_valid",
      "messages": [
        {
          "token_class": "AccessToken",
          "token_type": "access",
          "message": "Token is invalid or expired"
        }
      ]
    }
    ```
    

[*エンドポイントの一覧へ*](https://www.notion.so/DRF-3c466d3c90d6481287bcc09ce1f296aa)

---

## ノートの詳細を確認

ノートの詳細情報を取得するエンドポイント。

***jwt のapiKey が必須。***

### Request（GET）

**Parameters**

id （integer）: ノートID

**Request URL**

```bash
http://localhost:8000/api/v1/brains/{id}/
```

**Request body**

なし

**Curl**

```bash
curl -X 'GET' \
  'http://localhost:8000/api/v1/brains/2/' \
  -H 'accept: application/json' \
  -H 'Authorization: JWT eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJ0b2tlbl90eXBlIjoiYWNjZXNzIiwiZXhwIjoxNjczNjgzMTcwLCJqdGkiOiI4YTI1MGYyYTU0ZmE0NWI0ODhkNDgzZWQ4OTc2NGIxNiIsInVzZXJfaWQiOjJ9.ZhWO0gRf8JdPIGaONPyBgtIJvYVARNqzoY7UX8PymY4'
```

### Response

**Server response**

**Code : 200**

**Response body**

```bash
{
  "id": 2,
  "author": 2,
  "user": 2,
  "title": "バナナを食べるヨシダ",
  "keyword": "バナナ,鳥取",
  "text_uri": "string",
  "image_uri": "string",
  "created_at": "2023-01-14T02:32:03.165640+09:00",
  "updated_at": "2023-01-14T02:32:03.166054+09:00",
  "is_public": true
}
```

**Code: 404**

- {id}：ノートID が存在しない場合
    
    **Response body**
    
    ```bash
    {
      "detail": "見つかりませんでした。"
    }
    ```
    

**Code: 401**

- JWT apiKey の期限が切れている場合
    
    **Response body**
    
    ```bash
    {
      "detail": "Given token not valid for any token type",
      "code": "token_not_valid",
      "messages": [
        {
          "token_class": "AccessToken",
          "token_type": "access",
          "message": "Token is invalid or expired"
        }
      ]
    }
    ```
    

[*エンドポイントの一覧へ*](https://www.notion.so/DRF-3c466d3c90d6481287bcc09ce1f296aa)

---

## ノートを更新

ノートの内容を更新するエンドポイント。

***jwt のapiKey が必須。***

### Request（PATCH）

**Parameters**

id （integer）: ノートID

**Request URL**

```bash
http://localhost:8000/api/v1/brains/{id}/
```

**Request body**

```bash
{
  "title": "バナナを食べるサル"
}
```

**Curl**

```bash
curl -X 'PATCH' \
  'http://localhost:8000/api/v1/brains/2/' \
  -H 'accept: application/json' \
  -H 'Authorization: JWT eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJ0b2tlbl90eXBlIjoiYWNjZXNzIiwiZXhwIjoxNjczNjgzMTcwLCJqdGkiOiI4YTI1MGYyYTU0ZmE0NWI0ODhkNDgzZWQ4OTc2NGIxNiIsInVzZXJfaWQiOjJ9.ZhWO0gRf8JdPIGaONPyBgtIJvYVARNqzoY7UX8PymY4' \
  -H 'Content-Type: application/json' \
  -H 'X-CSRFTOKEN: pBSai4yH4cdGayg0ws6zcTV0llKrKyzwc3HanYspPpU1R6SaUDSWIkGmpygko9Wa' \
  -d '{
  "title": "バナナを食べるサル"
}'
```

### Response

**Server response**

**Code : 200**

**Response body**

```bash
{
  "id": 2,
  "author": 2,
  "user": 2,
  "title": "バナナを食べるサル",
  "keyword": "バナナ,鳥取",
  "text_uri": "string",
  "image_uri": "string",
  "created_at": "2023-01-14T02:32:03.165640+09:00",
  "updated_at": "2023-01-14T16:54:55.316603+09:00",
  "is_public": true
}
```

**Code: 400**

- 入力された値が不正の場合
    
    **Response body**
    
    ```bash
    {
      "title": [
        "この項目が255文字より長くならないようにしてください。"
      ]
    }
    ```
    

**Code: 404**

- {id}：ノートID が存在しない場合
    
    **Response body**
    
    ```bash
    {
      "detail": "見つかりませんでした。"
    }
    ```
    

**Code: 401**

- JWT apiKey の期限が切れている場合
    
    **Response body**
    
    ```bash
    {
      "detail": "Given token not valid for any token type",
      "code": "token_not_valid",
      "messages": [
        {
          "token_class": "AccessToken",
          "token_type": "access",
          "message": "Token is invalid or expired"
        }
      ]
    }
    ```
    

[*エンドポイントの一覧へ*](https://www.notion.so/DRF-3c466d3c90d6481287bcc09ce1f296aa)

---

## ノートを削除

ノートを削除するエンドポイント。

***jwt のapiKey が必須。***

### Request（DELETE）

**Parameters**

id （integer）: ノートID

**Request URL**

```bash
http://localhost:8000/api/v1/brains/{id}/
```

**Request body**

なし

### Response

**Server response**

**Code : 204**

**Response body**

なし

**Code: 404**

- {id}：ノートID が存在しない場合
    
    **Response body**
    
    ```bash
    {
      "detail": "見つかりませんでした。"
    }
    ```
    

**Code: 401**

- JWT apiKey の期限が切れている場合
    
    **Response body**
    
    ```bash
    {
      "detail": "Given token not valid for any token type",
      "code": "token_not_valid",
      "messages": [
        {
          "token_class": "AccessToken",
          "token_type": "access",
          "message": "Token is invalid or expired"
        }
      ]
    }
    ```
    

[*エンドポイントの一覧へ*](https://www.notion.so/DRF-3c466d3c90d6481287bcc09ce1f296aa)

---

## 他ユーザのノート一覧を取得

他ユーザのノート一覧を取得するエンドポイント。

以下の条件のものを一覧取得。

- URLパラメータ（id）が同じユーザID
- `“is_public”: ture`

***jwt のapiKey が必須。***

### Request（GET）

**Parameters**

id （integer）: 他ユーザのユーザID

**Request URL**

```bash
http://localhost:8000/api/v1/brains/friends/{id}/
```

**Request body**

なし

**Curl**

```bash
curl -X 'GET' \
  'http://localhost:8000/api/v1/brains/friends/4/' \
  -H 'accept: application/json' \
  -H 'Authorization: JWT eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJ0b2tlbl90eXBlIjoiYWNjZXNzIiwiZXhwIjoxNjczNzk2OTU1LCJqdGkiOiIxOTVkZjI0NmI4YzE0ZjYxOThlMTU2ZWI5ODNmODc5OSIsInVzZXJfaWQiOjJ9.4L5TqZwwFCDRLdk_88lcFegeuk6UzipPZjhUl-kU_xo'
```

### Response

**Server response**

**Code : 200**

**Response body**

```bash
[
  {
    "id": 2,
    "author": 4,
    "user": 4,
    "title": "ドンキーコング",
    "keyword": "バナナ",
    "text_uri": null,
    "image_uri": "sample.png",
    "created_at": "2023-01-15T22:22:49+09:00",
    "updated_at": "2023-01-15T22:23:05.387460+09:00",
    "is_public": true
  },
  {
    "id": 3,
    "author": 4,
    "user": 4,
    "title": "ホンジーコング",
    "keyword": "サル",
    "text_uri": null,
    "image_uri": "sample.png",
    "created_at": "2023-01-15T23:17:13+09:00",
    "updated_at": "2023-01-15T23:17:34.064951+09:00",
    "is_public": true
  }
]
```

**Code: 401**

- JWT apiKey の期限が切れている場合
    
    **Response body**
    
    ```bash
    {
      "detail": "Given token not valid for any token type",
      "code": "token_not_valid",
      "messages": [
        {
          "token_class": "AccessToken",
          "token_type": "access",
          "message": "Token is invalid or expired"
        }
      ]
    }
    ```
    

**Code: 500**

- URLパラメータで渡されたユーザIDが存在しない or ノートが存在しない場合
    
    **Response body**
    
    ```bash
    Error: Internal Server Error
    ・・・
    ```
    

[*エンドポイントの一覧へ*](https://www.notion.so/DRF-3c466d3c90d6481287bcc09ce1f296aa)

---

## 承認済みのノート共有申請の一覧を取得

既に承認されたノート共有申請の一覧を取得するエンドポイント。

ノート共有申請の履歴を一覧取得する際に使用する。

ログインユーザがした申請とログインユーザに申請したものが取得される。

以下の条件のものを一覧取得。

- ログインユーザのIDと”user_to” or “user_from”が同じ
- `“apply”: true`
- `“rejection”: false`

***jwt のapiKey が必須。***

### Request（GET）

**Parameters**

なし

**Request URL**

```bash
http://localhost:8000/api/v1/brains/share/
```

**Request body**

```bash
[
  {
    "id": 1,
    "notified": true,
    "apply": true,
    "rejection": false,
    "register_at": "2023-01-14T18:50:38+09:00",
    "user_from": 2,
    "user_to": 3,
    "note": 2
  },
  {
    "id": 3,
    "notified": false,
    "apply": true,
    "rejection": false,
    "register_at": "2023-01-14T18:53:11+09:00",
    "user_from": 4,
    "user_to": 2,
    "note": 4
  }
]
```

**Curl**

```bash
curl -X 'GET' \
  'http://localhost:8000/api/v1/brains/share/' \
  -H 'accept: application/json' \
  -H 'Authorization: JWT eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJ0b2tlbl90eXBlIjoiYWNjZXNzIiwiZXhwIjoxNjczNjkzMzE2LCJqdGkiOiJlOWE1NWE4NjUzYWI0OTc1ODU3NjNkYzViY2NkNjM4MSIsInVzZXJfaWQiOjJ9.i326sLOK7w9wsGuype3JUsdOSDqnK47AqSYoiVW0w2o'
```

### Response

**Server response**

**Code : 200**

**Response body**

```bash
[
  {
    "id": 1,
    "notified": true,
    "apply": true,
    "rejection": false,
    "register_at": "2023-01-14T18:50:38+09:00",
    "user_from": 2,
    "user_to": 3,
    "note": 2
  },
  {
    "id": 3,
    "notified": false,
    "apply": true,
    "rejection": false,
    "register_at": "2023-01-14T18:53:11+09:00",
    "user_from": 4,
    "user_to": 2,
    "note": 4
  }
]
```

**Code: 401**

- JWT apiKey の期限が切れている場合
    
    **Response body**
    
    ```bash
    {
      "detail": "Given token not valid for any token type",
      "code": "token_not_valid",
      "messages": [
        {
          "token_class": "AccessToken",
          "token_type": "access",
          "message": "Token is invalid or expired"
        }
      ]
    }
    ```
    

[*エンドポイントの一覧へ*](https://www.notion.so/DRF-3c466d3c90d6481287bcc09ce1f296aa)

---

## ノート共有の申請

ログインユーザがフレンドに自分のノートを共有するエンドポイント。

***jwt のapiKey が必須。***

### Request（POST）

**Parameters**

なし

**Request URL**

```bash
http://localhost:8000/api/v1/brains/share/
```

**Request body**

```bash
{
  "user_to": 6,
  "note": 2
}
```

**Curl**

```bash
curl -X 'POST' \
  'http://localhost:8000/api/v1/brains/share/' \
  -H 'accept: application/json' \
  -H 'Authorization: JWT eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJ0b2tlbl90eXBlIjoiYWNjZXNzIiwiZXhwIjoxNjczNzAyOTQ1LCJqdGkiOiIwZmFkZDE5ZGE1MTQ0NzE2ODNiNmI5ZGNhOTk0YmZjNCIsInVzZXJfaWQiOjJ9.Igz7F8Uf4-X6DfBnZAR0c9knL2gBGzBre6Ybg6D_PmU' \
  -H 'Content-Type: application/json' \
  -H 'X-CSRFTOKEN: 4TZQibG9XK4FcniWbRaPZ9A3WL7YwQTLRlOQn5ARIXL0TVU6z2WcvAlp0YDRargp' \
  -d '{
  "user_to": 6,
  "note": 2
}'
```

### Response

**Server response**

**Code : 201**

**Response body**

```bash
{
  "id": 9,
  "notified": true,
  "apply": false,
  "rejection": false,
  "register_at": "2023-01-14T21:42:15.992500+09:00",
  "user_from": 2,
  "user_to": 6,
  "note": 2
}
```

**Code: 400**

- 入力された値が不正の場合
    
    **Response body**
    
    ```bash
    {
      "user_to": [
        "主キー \"10\" は不正です - データが存在しません。"
      ]
    }
    ```
    

**Code: 401**

- JWT apiKey の期限が切れている場合
    
    **Response body**
    
    ```bash
    {
      "detail": "Given token not valid for any token type",
      "code": "token_not_valid",
      "messages": [
        {
          "token_class": "AccessToken",
          "token_type": "access",
          "message": "Token is invalid or expired"
        }
      ]
    }
    ```
    

**Code: 500**

- 既に同じノート共有申請登録がされている場合
    
    **Response body**
    
    ```bash
    Error: Internal Server Error
    ・・・
    ```
    

[*エンドポイントの一覧へ*](https://www.notion.so/DRF-3c466d3c90d6481287bcc09ce1f296aa)

---

## 申請中のノート共有の一覧を取得

ログインユーザが申請中のノート共有の一覧を取得するエンドポイント。

以下の条件のものを一覧取得。

- ログインユーザのIDと“user_from”が同じ
- `“apply”: false`
- `“rejection”: false`

***jwt のapiKey が必須。***

### Request（GET）

**Parameters**

なし

**Request URL**

```bash
http://localhost:8000/api/v1/brains/share/request/
```

**Request body**

```bash
[
  {
    "id": 4,
    "notified": true,
    "apply": false,
    "rejection": false,
    "register_at": "2023-01-14T18:53:45+09:00",
    "user_from": 2,
    "user_to": 5,
    "note": 2
  },
  {
    "id": 9,
    "notified": true,
    "apply": false,
    "rejection": false,
    "register_at": "2023-01-14T21:42:15.992500+09:00",
    "user_from": 2,
    "user_to": 6,
    "note": 2
  }
]
```

**Curl**

```bash
curl -X 'GET' \
  'http://localhost:8000/api/v1/brains/share/request/' \
  -H 'accept: application/json' \
  -H 'Authorization: JWT eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJ0b2tlbl90eXBlIjoiYWNjZXNzIiwiZXhwIjoxNjczNzAyOTQ1LCJqdGkiOiIwZmFkZDE5ZGE1MTQ0NzE2ODNiNmI5ZGNhOTk0YmZjNCIsInVzZXJfaWQiOjJ9.Igz7F8Uf4-X6DfBnZAR0c9knL2gBGzBre6Ybg6D_PmU'
```

### Response

**Server response**

**Code : 200**

**Response body**

```bash
[
  {
    "id": 1,
    "notified": true,
    "apply": true,
    "rejection": false,
    "register_at": "2023-01-14T18:50:38+09:00",
    "user_from": 2,
    "user_to": 3,
    "note": 2
  },
  {
    "id": 3,
    "notified": false,
    "apply": true,
    "rejection": false,
    "register_at": "2023-01-14T18:53:11+09:00",
    "user_from": 4,
    "user_to": 2,
    "note": 4
  }
]
```

**Code: 401**

- JWT apiKey の期限が切れている場合
    
    **Response body**
    
    ```bash
    {
      "detail": "Given token not valid for any token type",
      "code": "token_not_valid",
      "messages": [
        {
          "token_class": "AccessToken",
          "token_type": "access",
          "message": "Token is invalid or expired"
        }
      ]
    }
    ```
    

[*エンドポイントの一覧へ*](https://www.notion.so/DRF-3c466d3c90d6481287bcc09ce1f296aa)

---

## フレンドからのノート共有申請の一覧を取得

ログインユーザが申請されたノート共有申請の一覧を取得するエンドポイント。

以下の条件のものを一覧取得。

- ログインユーザのIDと“user_to”が同じ
- `“apply”: false`
- `“rejection”: false`

***jwt のapiKey が必須。***

### Request（GET）

**Parameters**

なし

**Request URL**

```bash
http://localhost:8000/api/v1/brains/share/request/answer/
```

**Request body**

なし

**Curl**

```bash
curl -X 'GET' \
  'http://localhost:8000/api/v1/brains/share/request/answer/' \
  -H 'accept: application/json' \
  -H 'Authorization: JWT eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJ0b2tlbl90eXBlIjoiYWNjZXNzIiwiZXhwIjoxNjczNzAyOTQ1LCJqdGkiOiIwZmFkZDE5ZGE1MTQ0NzE2ODNiNmI5ZGNhOTk0YmZjNCIsInVzZXJfaWQiOjJ9.Igz7F8Uf4-X6DfBnZAR0c9knL2gBGzBre6Ybg6D_PmU'
```

### Response

**Server response**

**Code : 200**

**Response body**

```bash
[
  {
    "id": 5,
    "notified": true,
    "apply": false,
    "rejection": false,
    "register_at": "2023-01-14T18:54:36+09:00",
    "user_from": 6,
    "user_to": 2,
    "note": 6
  },
  {
    "id": 11,
    "notified": true,
    "apply": false,
    "rejection": false,
    "register_at": "2023-01-14T22:05:45+09:00",
    "user_from": 6,
    "user_to": 2,
    "note": 7
  }
]
```

**Code: 401**

- JWT apiKey の期限が切れている場合
    
    **Response body**
    
    ```bash
    {
      "detail": "Given token not valid for any token type",
      "code": "token_not_valid",
      "messages": [
        {
          "token_class": "AccessToken",
          "token_type": "access",
          "message": "Token is invalid or expired"
        }
      ]
    }
    ```
    

[*エンドポイントの一覧へ*](https://www.notion.so/DRF-3c466d3c90d6481287bcc09ce1f296aa)

---

## ノート共有申請の更新

フレンドからのノート共有申請とログインユーザが申請したノート共有申請のフラグを変更するエンドポイント。

***jwt のapiKey が必須。***

### Request（PATCH）

**Parameters**

note（integer）: ノートID

user_to（integer）: 申請先のログインユーザのユーザID

**Request URL**

```bash
http://localhost:8000/api/v1/brains/share/{note}/{user_to}/
```

**Request body**

```json
{
  "notified": false,    # 通知フラグ。通知を消す場合は"false"
  "apply": false,      # 承認フラグ。ノート共有申請を承認する場合は"true"
  "rejection": false   # 拒否フラグ。ノート共有申請を拒否する場合は"true"
}
```

デフォルトでは下のようになっています。PATCHなので更新する項目以外は省略可能です。

```json
"notified": true,
"apply": false,
"rejection": false
```

**Curl**

```bash
curl -X 'PATCH' \
  'http://localhost:8000/api/v1/brains/share/2/6/' \
  -H 'accept: application/json' \
  -H 'Authorization: JWT eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJ0b2tlbl90eXBlIjoiYWNjZXNzIiwiZXhwIjoxNjczNzA2ODcxLCJqdGkiOiIwMjIzYTMxNTcxYjE0ODE0ODBjMTIyZDcyOGEyNjgyOCIsInVzZXJfaWQiOjJ9.uGB3rhtcdbaqLMy0cAYzctFe7AZJtTx4YpvNINZt3lE' \
  -H 'Content-Type: application/json' \
  -H 'X-CSRFTOKEN: 4TZQibG9XK4FcniWbRaPZ9A3WL7YwQTLRlOQn5ARIXL0TVU6z2WcvAlp0YDRargp' \
  -d '{
  "notified": false,
  "apply": false,
  "rejection": false
}'
```

### Response

**Server response**

**Code : 201**

**Response body**

```bash
{
  "id": 9,
  "notified": false,
  "apply": false,
  "rejection": false,
  "register_at": "2023-01-14T21:42:15.992500+09:00",
  "user_from": 2,
  "user_to": 6,
  "note": 2
}
```

**Code: 404**

- 入力されたURLパタメータが不正の場合
    
    **Response body**
    
    ```bash
    {
      "detail": "見つかりませんでした。"
    }
    ```
    

**Code: 401**

- JWT apiKey の期限が切れている場合
    
    **Response body**
    
    ```bash
    {
      "detail": "Given token not valid for any token type",
      "code": "token_not_valid",
      "messages": [
        {
          "token_class": "AccessToken",
          "token_type": "access",
          "message": "Token is invalid or expired"
        }
      ]
    }
    ```
    

[*エンドポイントの一覧へ*](https://www.notion.so/DRF-3c466d3c90d6481287bcc09ce1f296aa)

---

## ノート共有申請の取消

ログインユーザがフレンドに申請したノート共有申請の削除をするエンドポイント。

***jwt のapiKey が必須。***

### Request（DELETE）

**Parameters**

note（integer）: ノートID

user_to（integer）: 申請先のログインユーザのユーザID

**Request URL**

```bash
http://localhost:8000/api/v1/brains/share/{note}/{user_to}/
```

**Request body**

なし

**Curl**

```bash
curl -X 'DELETE' \
  'http://localhost:8000/api/v1/brains/share/2/6/' \
  -H 'accept: */*' \
  -H 'Authorization: JWT eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJ0b2tlbl90eXBlIjoiYWNjZXNzIiwiZXhwIjoxNjczNzA2ODcxLCJqdGkiOiIwMjIzYTMxNTcxYjE0ODE0ODBjMTIyZDcyOGEyNjgyOCIsInVzZXJfaWQiOjJ9.uGB3rhtcdbaqLMy0cAYzctFe7AZJtTx4YpvNINZt3lE' \
  -H 'X-CSRFTOKEN: 4TZQibG9XK4FcniWbRaPZ9A3WL7YwQTLRlOQn5ARIXL0TVU6z2WcvAlp0YDRargp'
```

### Response

**Server response**

**Code : 204**

**Response body**

なし

**Code: 404**

- 入力されたURLパタメータが不正の場合
    
    **Response body**
    
    ```bash
    {
      "detail": "見つかりませんでした。"
    }
    ```
    

**Code: 401**

- JWT apiKey の期限が切れている場合
    
    **Response body**
    
    ```bash
    {
      "detail": "Given token not valid for any token type",
      "code": "token_not_valid",
      "messages": [
        {
          "token_class": "AccessToken",
          "token_type": "access",
          "message": "Token is invalid or expired"
        }
      ]
    }
    ```
    

[*エンドポイントの一覧へ*](https://www.notion.so/DRF-3c466d3c90d6481287bcc09ce1f296aa)

---

## ユーザ検索

***jwt のapiKey が必須。***

ユーザの検索に使用するエンドポイント。

検索対象のフィールドは、

- id：ユーザのID
- username：ユーザ名
- tag：タグ

### Request（GET）

**Request URL**

```bash
http://localhost:8000/api/v1/search/
```

**Request Parameter**

- 一つの文字列を検索する場合

```bash
http://localhost:8000/api/v1/search/?get={検索する文字列}
```

検索したい文字列の先頭に、`?get=` を付けます。?は初回のみ。

- 複数の文字列を検索する場合（文字数制限まで可能）

```json
http://localhost:8000/api/v1/search/?get={検索する文字列}&get={検索する文字列}
```

複数の検索を行う際は、＆で結合します。

`id`・`username`・`tag`全て`get=` でクエリパラメータを送って使用できます。

### Response

**Server response**

**Code : 200**

**Response body**

```json
[
    {
        "id": 4,
        "username": "yoshida",
        "icon_uri": "http://localhost:8000/media/icon/default.png",
        "tag": null
    }
]
```

**Code: 401**

- JWT apiKey の期限が切れている場合
    
    **Response body**
    
    ```bash
    {
      "detail": "Given token not valid for any token type",
      "code": "token_not_valid",
      "messages": [
        {
          "token_class": "AccessToken",
          "token_type": "access",
          "message": "Token is invalid or expired"
        }
      ]
    }
    ```
    

[*エンドポイントの一覧へ*](https://www.notion.so/DRF-3c466d3c90d6481287bcc09ce1f296aa)

---