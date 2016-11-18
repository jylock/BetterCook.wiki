## /template
### GET
- Requires param `page`, whose value is the page file name in "templates" folder, without `.html`
- Example
```
GET /template?page=recipe1
```
Server renders "templates/recipe1.html" with {{.username}} in template data

## /login
### GET
- Gets the login page, "templates/login.html"

### POST
- Requires form-data with key `username`
- Logs user in (without auth) and sets `login-session` cookie

## /logout
### GET
- Logs user out and clears `login-session` cookie

## /comments
### POST
- Requires form-data with key `recipe` string, `rating` int, `comment` string
- Should only be called by a logged in user
- Server saves the comment for this `recipe`

## /store
### POST
- Requires form-data `key` and `value`
- Stores the KV pair into user storage
- Can only be used to store strings

### GET
- Requires param `key`
- Server returns the value stored under the `key`
- Example
```
GET /store?key=favorites
```

## /recipe
### GET
- Requires param `recipe`, the ID of the recipe
- Server returns `/templates/recipe_template.html`

## /recipethumbnail
### GET
- Requires param `recipe`, the ID of the recipe
- Server returns `/templates/thumbnail_template.html`

## /recipebudget
### GET
- Requires param `recipe`, the ID of the recipe
- Server returns `/templates/budget_template.html`

## /recipecomments
### GET
- Requires param `recipe`, the ID of the recipe
- Server returns `/templates/comments_template.html`

## /allrecipes
### GET
- No param required
- Server returns all recipes in a JSON array