### `POST` Login


You'll need to login with your Picobrew credentials and get a session cookie before doing anything else.  The `rack.session` cookie obtained from the login call should be set on all subsequent calls.

```
/login
```
  
**Headers**

```
Content-Type   application/x-www-form-urlencoded
```

**Body**

```
password={{password}}
user={{username}}
```

**Response**

* Code: 303
* `Set-Cookie: rack.session={rack.session}`


### `GET` Get All Recipes

```
/api/recipes
```

**Response**

```
```

### `GET` Get All Sesions

```
/api/sessions
```

**Response**

```
```

### `GET` Get Recipe

```
/api/recipe/{recipe_id}/recipe
```

**Response**

```
```

### `GET` Get Recipe Control Program

```
/api/recipe/{recipe_id}/control
```

**Response**

```
```

### `GET` Get Recipe Sessions

```
/api/recipe/{recipe_id}/control
```

**Response**

```
```

### `GET` Get Session Log

```
/api/session/{session_id}/log
```

**Response**

```
```

### `GET` Get Sesion Notes

```
/api/session/{session_id}/notes
```

**Response**

```
```

### `GET` Logout

```
/logout
```
