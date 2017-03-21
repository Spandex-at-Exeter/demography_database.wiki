```
class Auth:
    CLIENT_ID = ('ask simon/danny for client ID'
                 '.apps.googleusercontent.com')
    CLIENT_SECRET = 'ask simon/danny for client key'
    REDIRECT_URI = 'http://127.0.0.1:5000/auth/oauth2callback'
# check whether the server is on https or http
    AUTH_URI = 'https://accounts.google.com/o/oauth2/auth'
    TOKEN_URI = 'https://accounts.google.com/o/oauth2/token'
    USER_INFO = 'https://www.googleapis.com/userinfo/v2/me'
    SCOPE = ['https://www.googleapis.com/auth/plus.login','https://www.googleapis.com/auth/userinfo.email']
```