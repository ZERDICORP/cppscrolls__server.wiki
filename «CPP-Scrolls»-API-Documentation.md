> Root: [http://188.187.188.37:8080/api/](http://188.187.188.37:8080/api/)

# 🎭 Status List
```
0 | OK
1 | INVALID_REQUEST
2 | EMPTY_IMAGE_DATA
3 | INVALID_NICKNAME
4 | INVALID_EMAIL
5 | INVALID_LOGIN
6 | INVALID_PASSWORD
7 | INVALID_SIDE
8 | INVALID_FIELD_TYPE
9 | INVALID_IMAGE
10 | INVALID_TITLE
11 | INVALID_ID
12 | INVALID_TOPICS
13 | USER_ALREADY_EXIST
14 | USER_NOT_CONFIRMED
15 | NICKNAME_ALREADY_IN_USE
16 | INVALID_TOKEN
17 | WRONG_LOGIN_OR_PASSWORD
18 | USER_DOES_NOT_EXIST
19 | ACCESS_DENIED
20 | ACCOUNT_REMOVED
21 | SCROLL_DOES_NOT_EXIST
22 | SCROLL_CREATION_LIMIT
23 | SCROLL_HAS_NOT_BEEN_VISITED
24 | SCROLL_HAS_NO_SOLUTION
25 | TOPIC_DOES_NOT_EXIST
26 | TOPIC_DOES_NOT_CONTAIN_SCROLLS
27 | USER_HAS_NO_SCROLLS
28 | NO_SCROLLS_ON_YOUR_SIDE
39 | TOKEN_EXPIRED
30 | NOTHING_TO_CHANGE
31 | PROGRAM_IS_ALREADY_RUNNING
```

# 🎯 Endpoints

## 🟢 GET | Get user

`/user/<user_id:string>`
```
# Response
{
  "status": <int>,
  "user": {
    "nickname": <string>,
    "bio": <string>,
    "image": <string>,
    "points_loss": <int>,
    "score": <int>,
    "side": <int>
  }
}
```

## 🟢 GET | Get topics

`/topics/<side>/<page>`  
`/matched_topics/<pattern>`
```
# Response
{
  "status": <int>,
  "topics": [
     <string>
  ]
}
```

## 🟢 GET | Rating

`/rating`
```
# Response
{
  "status": <int>,
  "bright_side": {
    "score": <int>,
    "best_user_id": <string>,
    "best_user_image": <string>
  },
  "dark_side": {
    "score": <int>,
    "best_user_id": <string>,
    "best_user_image": <string>
  }
}
```

## 🟢 GET | Get random scroll

`/<side:int>/scroll`
```
# Response
{
  "status": <int>,
  "scroll_id": <string>
}
```

## 🟢 GET | Get scroll
   
`/scroll/<scroll_id:string>`
```
# Response
{
  "status": <int>,
  "scroll": {
    "title": <string>,
    "bad_marks": <int>,
    "bad_mark": <boolean>,
    "bad_reputation": <boolean>,
    "solution": <string>,
    "description": <string>,
    "script_func": <string>,
    "successful_attempts": <int>,
    "unsuccessful_attempts": <int>,
    "views": <int>,
    "author_id": <string>,
    "author_image": <string>,
    "topics": [
      <string>
    ]
  }
}
```

## 🟢 GET | Get scrolls

`/scrolls/<side:int>/<topic:string>/<page:int>`  
`/user/<user_id:string>/scrolls/<page:int>`  
`/user/history/<page:int>`
```
# Response
{
  "status": <int>,
  "scrolls": [
    {
      "id": <string>,
      "title": <string>,
      "description": <string>,
      "successful_attempts": <int>,
      "unsuccessful_attempts": <int>,
      "author_image": <string>,
      "bad_reputation": <boolean>,
      "solved": <boolean>,
      "views": <int>
    }
  ]
}
```

## :yellow_circle: POST | Sign Up

`/signup`
```
# Request
{
  "nickname": <string>,
  "email": <string>,
  "password": <string>,
  "side": <int>
}

# Response
{
  "status": <int>
}
```

## :yellow_circle: POST | Sign In

`/signin`
```
# Request
{
  "login": <string>,
  "password": <string>
}

# Response
{
  "status": <int>,
  "token": <string>,
  "uid": <string>
}
```

## :yellow_circle: POST | Solve scroll
```
`/solve`

# Request
{
  "scroll_id": <string>,
  "solution": <string>
}

# Response
{
  "status": <int>,
  "error": <boolean>,
  "output": <string>,
  "time": <int>
}
```

## :yellow_circle: POST | Bad mark

`/bad_mark`
```        
# Request
{
  "scroll_id": <string>
}

# Response
{
  "status": <int>
}
```

## :yellow_circle: POST | Create scroll

`/scroll`
```
# Request
{
  "title": <string>,
  "description": <string>,
  "script_func": <string>,
  "test_func": <string>,
  "topics": [
    <string>
  ]
}

# Response
{
  "status": <int>,
  "scroll_id": <string>
}
```

## :large_blue_circle: PUT | Email confirmation events

`/user/confirm`  
`/user/delete/confirm`  
`/user/password_update/confirm`
```
# Request
{
  "token": <string>
}

# Response
{
  "status": <int>,
  "side": <int>
}
```

## :large_blue_circle: PUT | Update nickname

`/user`
```
# Request
{
  "nickname": <string>
}

# Response
{
  "status": <int>
}
```

## :large_blue_circle: PUT | Update bio

`/user`
```
# Request
{
  "bio": <string>
}

# Response
{
  "status": <int>
}
```

## :large_blue_circle: PUT | Update password

`/user`
```
# Request
{
  "password": <string>,
  "new_password": <string>
}

# Response
{
  "status": <int>
}
```

## :large_blue_circle: PUT | Update profile image

`/user/image`
```
# Request
<image:binary>

# Response
{
  "status": <int>
}
```

## :large_blue_circle: PUT | Update scroll

`/scroll`
```
# Request
{
  "scroll_id": <string>,
  "title": <string>,
  "description": <string>,
  "script_func": <string>,
  "test_func": <string>,
  "topics": [
     <string>
  ]
}

# Response
{
   "status": <int>
}
```

## :red_circle: DELETE | Delete account

`/user`
```
# Request
{
  "password": <string>
}

# Response
{
  "status": <int>
}
```

## :red_circle: DELETE | Delete scroll

`/scroll`
```
# Request
{
   "scroll_id": <string>
}

# Response
{
   "status": <int>
}
```