## 「食べたいもの」テーブル
```sql
create table food(
  user_id varchar(255), // 登録した人のLINEのuserId
  recipeTitle varchar(255), // レシピのタイトル
  recipeUrl varchar(255), // レシピのURL
  imageUrl varchar(255), // 料理の画像
  recipeMaterial SET(varchar(255)), // 材料
  recipeIndication varchar(5) // 調理時間目安
  recipeCost varchar(9), // 費用目安
  created_at datetime2(0), // 登録した日
  updated_at datetime2(0), // 更新日時(add2listが設定された時も変更)初期値はcreated_atと同値
  add2list int // 0は買い物かごに入れない, 1は買い物かごに入れる
)
```