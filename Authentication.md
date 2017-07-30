Authentication is the process of obtaining an access token from the resource server, `fiveringsdb.com`. The process is in two steps. First, obtaining an access token from the authorization server, `metagame.cards`. Second, exchanging this token against another token from the resource server.

# Initialization of the process

When the client needs to access a secured resource and it doesn't possess an access token for it, it's time to obtain one. The process begins with opening a **child window** to GET the resource `/auth/init`.

```javascript
var authWindow = window.open('https://fiveringsdb.com/auth/init');
```

It is imperative that `/auth/init` is requested from a child window. A check is made to ensure that, with `postMessage`: the child window sends a message with a `targetOrigin` at `https://fiveringsdb.com`. The main window must receive it, validate its origin (`https://fiveringsdb.com`) and source (`authWindow`). Then it must send a message back to the child window with a `targetOrigin` at `https://fiveringsdb.com`. The child window must receive that message, validate it and continue the authentication process by redirecting its location to `https://metagame.cards/auth`.

# Oauth2 with metagame

The authorization server at Metagame.cards will run a standard OAuth2 authorization_code flow: identifying the user, asking the user for permission to delegate access rights to FiveringsDB, redirecting the user agent to a redirect URL at `https://fiveringsdb.com/auth/code`. That resource will send a request back to Metagame.cards with the provided code and its client secret, and will received an access_token in response.

# Sending the access token to the client

The resource at `/auth/code` will then send a response to the user agent that will send the access token to the main window via, again, `postMessage`. The main window (the client of FiveringsDB) will not store that access token.

# Exchanging the Metagame access token

Upon reception of the access token, the client will send a POST request to `/token` with the access token in the JSON body. The server will use that token to send a request to Metagame asking for the details of the user account. This information will then be used by the server to create or update the user account on FiveringsDB. Then the server will create an access token and send it back to the client in a standard JSON response. The client will ask the user for permission to store this access token in the user agent permanent storage.

# Third-party clients

A third-party client will get an access token from Metagame.cards via the standard Oauth2 flow, implementing its own redirect URL and such. Then it will use the API endpoint `/token` to exchange that token with a FiveringsDB access token. In that sense, `/auth/init` and `/auth/code` are the only resources in the server that are not part of the API, but are reserved to the FiveringsDB client.
