# `/api/article`
Add an article and returns the new ID

### Types _POST_

## Parameters
NO

## Type _POST_

### Body
```json
{
  "category_id": "int",
  "article_title": "String",
  "article_body": "String",
  "publication_date": "Date",
  "tags_id": ["int", "int", "int", "..."]
}
```

### Returns

```json
{
  "article_id": "int",
  "category_id": "int",
  "category_name": "String",
  "article_title": "String",
  "article_body": "String",
  "publication_date": "Date",
  "tags_id": ["int", "int", "int", "..."]
}
```

***

# `/api/article/{id}`

Actions on an article selected by ID

### Types _GET_ | _UPDATE_ | _DELETE_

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



## Type _GET_ | _UPDATE_ 

### Returns
```json
{
  "article_id": "int",
  "category_id": "int",
  "category_name": "String",
  "article_title": "String",
  "article_body": "String",
  "tags_id": ["int", "int", "int", "..."]
}
```

## Type _DELETE_
### Returns
```json
{
  "article_id": "int",
  "status": "deleted | failure"
}
```

***

# `/api/articles`
Returns all existing articles

### Types _GET_

***

# `/api/articles/category/{id}`
Returns all articles in a category

### Types _GET_

## Parameters
<table>
  <thead>
    <th>Parameter</th>
    <th>Role</th>
  </thead>
  <tbody>
    <tr>
      <td>{id}</td>
      <td>Category ID</td>
    </tr>
  </tbody>
</table>

***

# `/api/article/tags/[tags]`
Return all articles with tag list

### Types _GET_

## Parameters
<table>
  <thead>
    <th>Parameter</th>
    <th>Role</th>
  </thead>
  <tbody>
    <tr>
      <td>[tags]</td>
      <td>List of tags ID separated by comas</td>
    </tr>
  </tbody>
</table>

***

# `/api/category`
Add a category

### Types _POST_

***

# `/api/categories`
Return all existing categories

### Types _GET_

***

# `/api/category/{id}`
Return information on a category

### Types _GET_ | _UPDATE_ | _DELETE_

## Parameters
<table>
  <thead>
    <th>Parameter</th>
    <th>Role</th>
  </thead>
  <tbody>
    <tr>
      <td>{id}</td>
      <td>Category ID</td>
    </tr>
  </tbody>
</table>

***

# `/api/tag`
Create a new tag and return the new ID

### Types _POST_

***

# `/api/tags`
Return all existing tags

### Types _GET_

***

# `/api/tag/{id}`
Return tag information

### Types _GET_ | _UPDATE_ | _DELETE_

## Parameters
<table>
  <thead>
    <th>Parameter</th>
    <th>Role</th>
  </thead>
  <tbody>
    <tr>
      <td>{id}</td>
      <td>Tag ID</td>
    </tr>
  </tbody>
</table>

***

# `/api/user`
Create new user and return ID

### Types _POST_

***

# `/api/user/{id}`
Return information of specified ID

### Types _GET_ | _UPDATE_ | _DELETE_

## Parameters
<table>
  <thead>
    <th>Parameter</th>
    <th>Role</th>
  </thead>
  <tbody>
    <tr>
      <td>{id}</td>
      <td>User ID</td>
    </tr>
  </tbody>
</table>

***

# `/api/users`
Return users list

### Types _GET_

***

# `/api/article/{id}/comment`
Add new comment on article

### Types _POST_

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

***

# `/api/article/{id}/comments`
Return comments on specidied article

### Types _GET_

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

***

# `/api/article/{id_article}/comment/{id_comment}`
Actions on specified comments of an article

### Types _GET_ | _UPDATE_ | _DELETE_

## Parameters
<table>
  <thead>
    <th>Parameter</th>
    <th>Role</th>
  </thead>
  <tbody>
    <tr>
      <td>{id_article}</td>
      <td>Article ID</td>
    </tr>
    <tr>
      <td>{id_comment}</td>
      <td>Comment ID</td>
    </tr>
  </tbody>
</table>