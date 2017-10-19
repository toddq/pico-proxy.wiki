## Login - _POST_ 


You'll need to login with your Picobrew credentials and get a session cookie before doing anything else.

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


## Get All Recipes - _GET_

```
/api/recipes
```

**Headers**

```
Cookie rack.session={{rack.session}}
```

