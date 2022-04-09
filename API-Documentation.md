# «CPP Scrolls» API Documentation

##### Root: [http://188.187.188.37:8080/api/](http://188.187.188.37:8080/api/)

## Docs map

*   ##### 🎭 [Status List](#status-list)

*   ##### 🎯 Endpoints

    *   ###### 🟢 [Sign Up](#sign-up)

    *   ###### 🟢 [Confirm user](#confirm-user)

    *   ###### 🟢 [Sign In](#sign-in)

    *   ###### 🟢 [Update profile](#update-nickname)

    *   ###### 🟢 [Update profile](#update-bio)

    *   ###### 🟢 [Update profile](#update-password)

    *   ###### 🟢 [Update profile image](#update-profile-image)
    
    *   ###### 🟢 [Get user](#get-user)
    
    *   ###### 🟢 [Delete account](#delete-account)

    *   ###### 🟢 [Rating](#rating)
    
    *   ###### 🟢 [Get random scroll](#get-random-scroll)
    
    *   ###### 🟢 [Get scroll](#get-scroll)
    
    *   ###### 🟢 [Solve scroll](#solve-scroll)

    *   ###### 🟢 [Bad mark](#bad-mark)

    *   ###### 🟢 [Get scrolls](#get-scrolls)

    *   ###### 🟢 [Create scroll](#create-scroll)

    *   ###### 🟢 [Update scroll](#update-scroll)

    *   ###### 🟢 [Delete scroll](#delete-scroll)
    
    *   ###### 🟢 [Get topics](#get-topics)

* * *
## Status List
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
* * *

## Sign Up

🟢 `POST /signup`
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

## Confirm user

🟢 `POST /user/confirm`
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

## Sign In

🟢 `POST /signin`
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

## Update nickname

🟢 `PUT /user`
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

## Update bio

🟢 `PUT /user`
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

## Update password

🟢 `PUT /user`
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

## Update profile image

🟢 `PUT /user/image`
```
# Request
<image:binary>

# Response
{
  "status": <int>
}
```

## Get user

🟢 `GET /user/<user_id:string>`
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

## Delete account

🟢 `DELETE /user`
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

## Rating

🟢 `GET /rating`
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

## Get random scroll

🟢 `GET /<side:int>/scroll`
```
# Response
{
  "status": <int>,
  "scroll_id": <string>
}
```

## Get scroll
   
🟢 `GET /scroll/<scroll_id:string>`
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

## Solve scroll
```
🟢 `POST /solve`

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

## Bad mark

:green_circle: `POST /bad_mark`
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

## Get scrolls

:green_circle: `GET /scrolls/<side:int>/<topic:string>/<page:int>` </br>
:green_circle: `GET /user/<user_id:string>/scrolls/<page:int>` </br>
:green_circle: `GET /user/history/<page:int>`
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

## Create scroll

🟢 `POST /scroll`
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

## Update scroll

🟢 `PUT /scroll`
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

## Delete scroll

🟢 `DELETE /scroll`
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

## Get topics

🟢 `GET /topics/<side>/<page>` </br>
🟢 `GET /matched_topics/<pattern>`
```
# Response
{
  "status": <int>,
  "topics": [
     <string>
  ]
}
```