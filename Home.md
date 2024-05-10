Habit Tracker API documentation.

# Users
## GET `/api/users`
Gets the user based on the current session user_id.\
Return a JSON object that looks like:\

```    {
    "username": "(usernamedata)",
    "email": "(emaildata)",
    "id": "(userid)",
    }
```
## POST `/api/users`
Creates a new user data. When used in javascript you should JSON.stringify an object that looks like this:\
```{
    "username": "(usernamedata)",
    "email": "(emaildata)",
    "password": "(passworddata)"
    }
```
## POST `/api/users/login`
Makes a post request to login a user. You should JSON.stringify a object that looks this:\
```{
    "email": "(emaildata)",
    "password": "(passworddata)"
    }
```

# Habits



