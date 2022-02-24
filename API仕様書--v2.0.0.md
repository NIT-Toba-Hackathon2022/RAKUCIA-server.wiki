# v1.0.0との変更
GraphQLを採用した

# Schema

```gql
type Food {
  add_to_list: Int
  id: ID!
  image_url: String!
  leave_flag: Int
  recipe_cost: String!
  recipe_indication: String!
  recipe_material: String!
  recipe_title: String!
  recipe_url: String!
  user_id: String!
}

input FoodCreateInput {
  image_url: String!
  recipe_cost: String!
  recipe_indication: String!
  recipe_material: String!
  recipe_title: String!
  recipe_url: String!
  user_id: String!
}

input FoodUpdateInput {
  add_to_list: Int!
  leave_flag: Int!
}

type Mutation {
  addFood(food_data: FoodCreateInput!): Food!
  deleteFood(user_id: String!): [Food!]!
  updateFood(id: Float!, update_data: FoodUpdateInput!): Food!
}

type Query {
  createList(user_id: String!): [Food!]!
}
```

- input type
```ts
@InputType()
export class FoodCreateInput {
  @Field(() => String, { nullable: false })
  @IsNotEmpty()
  @IsString()
  user_id: string;
  @Field(() => String, { nullable: false })
  @IsNotEmpty()
  @IsString()
  recipe_title: string;
  @Field(() => String, { nullable: false })
  @IsNotEmpty()
  @IsString()
  recipe_url: string;
  @Field(() => String, { nullable: false })
  @IsNotEmpty()
  @IsString()
  image_url: string;
  @Field(() => String, { nullable: false })
  @IsNotEmpty()
  @IsString()
  recipe_material: string;
  @Field(() => String, { nullable: false })
  @MinLength(4)
  @MaxLength(5)
  @IsNotEmpty()
  @IsString()
  recipe_indication: string;
  @Field(() => String, { nullable: false })
  @MinLength(4)
  @MaxLength(9)
  @IsNotEmpty()
  @IsString()
  recipe_cost: string;
}

@InputType()
export class FoodUpdateInput {
  @Field(() => Int, { nullable: false })
  @IsNotEmpty()
  @IsInt()
  @Min(0)
  @Max(1)
  leave_flag: number;
  @Field(() => Int, { nullable: false })
  @IsNotEmpty()
  @IsInt()
  @Min(0)
  @Max(1)
  add_to_list: number;
}
```

# API仕様

## Query

- ユーザーIDをもとに食べたいもののリストを作成するクエリ

```gql
query {
  createList (
    user_id
  ) {
      id
      user_id
      recipe_title
      recipe_url
      image_url
      recipe_material
      recipe_indication
      recipe_cost
      add_to_list
      leave_flag
  }
}
```

## Mutation

- 食べ物を追加するミューテーション

```gql
mutation {
  addFood (
    food_data: CreateFoodInput
  ) {
      id
      user_id
      recipe_title
      recipe_url
      image_url
      recipe_material
      recipe_indication
      recipe_cost
      add_to_list
      leave_flag
  }
}
```

- 与えられたidと紐づく食べ物のleave_flagとadd_to_listを変更できる

```gql
mutation {
  updateFood (
    id
    update_data: UpdateFoodInput
  ) {
      id
      user_id
      recipe_title
      recipe_url
      image_url
      recipe_material
      recipe_indication
      recipe_cost
      add_to_list
      leave_flag
  }
}
```

- 与えられたuser_idを保持する食べ物をすべて削除する(leave_flag === 0 && add_to_list === 0)

```gql
mutation {
  deleteFood (
    user_id
  ) {
      id
      user_id
      recipe_title
      recipe_url
      image_url
      recipe_material
      recipe_indication
      recipe_cost
      add_to_list
      leave_flag
  }
}
```