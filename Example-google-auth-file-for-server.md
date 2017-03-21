```
class Auth:
    CLIENT_ID = ('341811019185-ebbih0ks31chf3464au11f35kl2pd7am'
                 '.apps.googleusercontent.com')
    CLIENT_SECRET = 'QJYQkMy7DyKm4LbAL7GbaW7q'
#    REDIRECT_URI = 'http://127.0.0.1:5000/auth/oauth2callback'
# check whether the server is on https or http
    AUTH_URI = 'https://accounts.google.com/o/oauth2/auth'
    TOKEN_URI = 'https://accounts.google.com/o/oauth2/token'
    USER_INFO = 'https://www.googleapis.com/userinfo/v2/me'
    SCOPE = ['https://www.googleapis.com/auth/plus.login','https://www.googleapis.com/auth/userinfo.email']
```