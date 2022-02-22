# **このAPIは古いものです**

## 「食べたいもの」の登録
`POST: /register`
```md
## フロント側から欲しいデータ
- このAPIを叩いた人のLINEのuser_id
- 「食べたいもの」の名前
```

## 買い物リストの生成
`POST: /generateList`
```md
## フロント側から欲しいデータ
- このAPIを叩いた人のLINEのuser_id
- 変更された「食べたいもの」一覧オブジェクト
```

## 「食べたいもの」一覧オブジェクトの取得
`GET: /listProperty`
```md
## フロント側から欲しいデータ
- このAPIを叩いた人のLINEのuser_id
```