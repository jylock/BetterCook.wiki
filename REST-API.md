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
### GET
- Requires param with key `recipe`, whose value is the recipe name
- Returns a JSON array of comments
- Comment data structure
```
type Comment struct {
	User   string
	Rating int
	Text   string
}
```
- Initial comments data is loaded from "comments/comments.json"
- Example
```
GET /comments?recipe=Recipe1
```
Server returns
```
[{"User":"liam","Rating":3,"Text":"pretty average"},{"User":"goat","Rating":4,"Text":"meh"}]
```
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