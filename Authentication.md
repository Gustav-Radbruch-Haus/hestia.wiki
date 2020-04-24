# Authentication
## What do we use?
The Authentication will follow the [JWT](https://jwt.io/introduction/) (JSON Web Token) authentication mechanism.

Therefore you will have to store 2 Tokens:
- Access-Token (expires after 5 minutes)
- Refresh-Token (expires after 24 hours)

So if you'll receive a HTTP-401 Error refresh your token. If that is not possible, then you need to reauthenticate.

**Make shure that ALL traffic is done over HTTPS!**

## How do I authenticate?

1.) Authenticate to retrieve token

2.) Send token with every request (when it's necessary)

After you have received your tokens, you can use your access token (not the refresh token! that will not work!) and provide it inside the request header.

Add to the header the part:

    Authorization: Bearer YOUR_ACCESS_TOKEN_STRING

curl-example:

    curl -H "Authorization: Bearer YOUR_ACCESS_TOKEN_STRING" http://<HOST>:<PORT>/api/some-protected-view/



# API Reference
***
### /api/auth/token/ - Retrieving Token | Authenticate
You can retrieve the tokens by sending a POST request to the API containing a JSON with the neccessary fields _username_ and _password_.

curl-example:

    curl \
      -X POST \
      -H "Content-Type: application/json" \
      -d '{"username": "davidattenborough", "password": "boatymcboatface"}' \
      http://<HOST>:<PORT>/api/auth/token/

Your will receive a response (if successfully authorized) with content (JSON) like:

    {  
    "access": "YOUR_ACCESS_TOKEN_STRING" , 
    "refresh": "YOUR_REFRESH_TOKEN_STRING"
    }

Store both tokens inside your application. 

### /api/auth/token/refresh - Refresh your access token

Since the access token will expire every 5 minutes (by default), you'll need to refresh your token. For this you'll need to access this endpoint.

curl-example:

    curl \
      -X POST \
      -H "Content-Type: application/json" \
      -d '{"refresh":"YOUR_REFRESH_TOKEN_STRING"}' \
      http://<HOST>:<PORT>/api/auth/token/refresh/

You'll receive a new access token (JSON):

    {"access":"YOUR_NEW_ACCESS_TOKEN"}
