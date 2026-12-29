# tetramorium-oauth

Login with Google, GitHub, Microsoft, GitLab, Discord and other OAuth 2 servers, for
[Tetramorium](https://github.com/bllyanos/tetramorium-lang).

**Status: experimental**, like Tetramorium itself. The API can change with every version. It needs Tetramorium 0.7.

## Installation

```sh
terium add github.com/bllyanos/tetramorium-oauth
```

## Usage

Register your program at the provider. You get a client id and a client secret, and say which URL the browser comes back to.
Then a login takes two routes:

```terium
import http
import log
import oauth
import options
import system

fn google() Provider do
  oauth.google(env("GOOGLE_ID"), env("GOOGLE_SECRET"), "https://shop.example/login/google/done")
end

fn env(name: String) String, do: options.unwrap(system.env(name))

fn route(request: Request) Response do
  match request.path do
    ["login", "google"] -> oauth.start(google(), "/cart")
    ["login", "google", "done"] -> match oauth.finish(google(), request) do
      Ok(login) -> http.text("Hello #{login.user.name}")     # start a session here
      Err(Denied) -> http.redirect("/login")
      Err(Failed(why)) -> do
        log.warn("login failed", {"why": why})
        http.redirect("/login?failed=1")
      end
    end
    _ -> http.status(404)
  end
end
```

After the login, start a session with the module [`sessions`](https://terium.editiano.com/library/sessions.html), and go on to `login.back`.

## Recognizing people

Look somebody up by `user.provider` and `user.id` together. These never change.

**Do not connect accounts by email address without a check.** `user.email` is only there if the provider says that the address belongs
to this person. Otherwise it is in `user.unverified_email`, and anybody may have typed it. With Microsoft, that is always so.

## What it takes care of

- **PKCE and `state`**: a stolen code is worth nothing, and nobody can finish a login that another browser has started.
- **No database**: what is needed until the browser returns is encrypted in a cookie, for 10 minutes. The key comes from the client secret, so
  any of several servers can finish a login.
- **`back` only leads to your own program**, and never to another site.
- **The client secret** only goes to the token URL of the provider, and never along a redirect.

## Other providers

For a server with OpenID Connect, like Keycloak or Auth0, make the provider yourself. The URLs are in its
`/.well-known/openid-configuration`:

```terium
oauth.Provider(
  name: "keycloak",
  authorize_url: "https://id.example/realms/shop/protocol/openid-connect/auth",
  token_url: "https://id.example/realms/shop/protocol/openid-connect/token",
  user_url: "https://id.example/realms/shop/protocol/openid-connect/userinfo",
  scopes: ["openid", "email", "profile"],
  client_id: "the client id",
  client_secret: "the client secret",
  callback: "https://shop.example/login/keycloak/done",
  read: oauth.read_openid,
)
```

For anything else, `read` is a function of your own. `oauth.get(tokens, url)` asks an API with the token of the user.

## Not included

- ID tokens are not read. The user comes from the provider over TLS instead, with a token that was just issued.
- Apple, which sends the browser back with a form and wants a signed client secret.

## Development

```sh
terium test
```

The tests use a provider of their own. No test logs in at the real ones.

## License

MIT or Apache-2.0, as you like.
