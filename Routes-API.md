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
|Parameters|   Role   |
|      ---:|   :---:  |
|      {id}|Article ID|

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

## Parameters
No

## Type _GET_
### Returns
```json
[
  {article_object},
  {article_object}
]
```

***

# `/api/articles/category/{id}`
Returns all articles in a category

### Types _GET_

## Parameters
|Parameters|   Role    |
|      ---:|   :---:   |
|      {id}|Category ID|

## Type _GET_
### Returns
```json
[
  {article_object},
  {article_object}
]
```

***

# `/api/article/tags/[tags]`
Return all articles with tag list

### Types _GET_

## Parameters
|Parameters|             Role                 |
|      ---:|             :---:                |
|    [tags]|List of tags ID separated by comas|

## Type _GET_
### Returns
```json
[
  {article_object},
  {article_object}
]
```

***

# `/api/category`
Add a category

### Types _POST_

## Parameters
No

## Type _POST_
### Body
```json
{
  "category_title": "String"
}
```

### Return
```json
{
  "category_id": "int",
  "category_title": "String"
}
```
***

# `/api/categories`
Return all existing categories

### Types _GET_

## Parameters
No

## Type _GET_
### Returns
```json
[
  {category_object},
  {category_object}
]
```

***

# `/api/category/{id}`
Return information on a category

### Types _GET_ | _UPDATE_ | _DELETE_

## Parameters
|Parameters|    Role     |
|      ---:|    :---:    |
|      {id}| Category ID |

## Type _GET_
### Return
```json
{ category_object }
```

## Type _UPDATE_
### Body
```json
{
  "category_id": "int",
  "category_title": "String"
}
```
### Returns
If JSON `category_id` is different than the Parameter URL ID, returns an error
```json
{ 
  "status": "error",
  "code": "500",
  "message: "Body ID different than URL ID"
}
```
Otherwise, it returns the modified category
```json
{
  category_object
}
```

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
|Parameters|    Role     |
|      ---:|    :---:    |
|      {id}|    Tag ID   |

***

# `/api/user`
Create new user and return ID

### Types _POST_

***

# `/api/user/{id}`
Return information of specified ID

### Types _GET_ | _UPDATE_ | _DELETE_

## Parameters
|Parameters|    Role     |
|      ---:|    :---:    |
|      {id}|   User ID   |

***

# `/api/users`
Return users list

### Types _GET_

***

# `/api/article/{id}/comment`
Add new comment on article

### Types _POST_

## Parameters
|Parameters|    Role     |
|      ---:|    :---:    |
|      {id}|  Article ID |

***

# `/api/article/{id}/comments`
Return comments on specidied article

### Types _GET_

## Parameters
|Parameters|    Role     |
|      ---:|    :---:    |
|      {id}|  Article ID |

***

# `/api/article/{id_article}/comment/{id_comment}`
Actions on specified comments of an article

### Types _GET_ | _UPDATE_ | _DELETE_

## Parameters
| Parameters |    Role     |
|        ---:|    :---:    |
|{id_article}|  Article ID |
|{id_comment}|  Comment ID |