# `/api/article`
Add an article and returns the new ID

## Parameters
nop

## Body
```json
{
  "category_id": int,
  "article_title": String,
  "article_body": String,
  "publication_date": Date,
  "tags_id": [int, int, int, ...]
}
```

## Returns

### POST

```json
{
  "article_id": int,
  "category_id": int,
  "category_name": String,
  "article_title": String,
  "article_body": String,
  "publication_date": Date,
  "tags_id": [int, int, int, ...]
}
```

***

# `/api/article/{id}`
Actions on an article selected by ID
## Parameters
<table>
  <thead>
    <th>Parameter</th>
    <th>Role</th>
  </thead>
  <tbody>
    <tr>
      <td>{id}</td>
      <td>Article ID</td>
    </tr>
  </tbody>
</table>

## Returns

### GET | UPDATE 

```json
{
  "article_id": int,
  "category_id": int,
  "category_name": String,
  "article_title": String,
  "article_body": String,
  "tags_id": [int, int, int, ...]
}
```

### DELETE
```json
{
  "article_id": int,
  "status": deleted | failure
}
```

***

# `/api/articles`
Returns all existing articles

# `/api/articles/category/{id}`
Returns all articles in a category

# `/api/article/tags/[tags]`
Return all articles with tag list

# `/api/category`
Add a category

# `/api/categories`
Return all existing categories

# `/api/category/{id}`
Return information on a category

# `/api/tag`
Create a new tag and return the new ID

# `/api/tags`
Return all existing tags

# `/api/tag/{id}`
Return tag information

# `/api/user`
Create new user and return ID

# `/api/user/{id}`
Return information of specified ID

# `/api/users`
Return users list

# `/api/article/{id}/comment`
Add new comment on article

# `/api/article/{id}/comments`
Return comments on specidied article

# `/api/article/{id_article}/comment/{id_comment}`
Return specified comment / Update comment / Delete comment