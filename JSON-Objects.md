# Article

```json
{
  "article_id": "int",
  "article_title": "String",
  "category_id": "int",
  "category_title": "String",
  "article_body": "String",
  "release_date": "Date",
  "tags_id": [
    "tag_id",
    "..."
  ]
}
```

# Category
```json
{
  "category_id": "int",
  "category_title": "String"
}
```

# Tag
```json
{
  "tag_id": "int",
  "tag_title": "String",
  "tag_color": "Hex",
  "tag_bg_color": "Hex"
}
```

# User
```json
{
  "user_id": "int",
  "user_name": "String",
  "user_picture": "URL",
  "user_mail": "Mail",
  "user_password": "SHA1_String"
}
```

# Comment
```json
{
  "article_id": "int",
  "user_id": "int",
  "comment": "String"
}