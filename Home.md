The [WP Business Reviews Server plugin](https://github.com/wordimpress/wp-business-reviews-server) provides authentication for platforms in the [WP Business Reviews Client plugin](https://github.com/wordimpress/wp-business-reviews). At this time, Facebook (OAuth2) is the only platform that requires server-side authentication. Other platforms are able to authenticate within the Client plugin.

## The Client-Server Relationship

- [WP Business Reviews Client plugin](https://github.com/wordimpress/wp-business-reviews) - Many instances hosted on users' WordPress sites.
- [WP Business Reviews Server plugin](https://github.com/wordimpress/wp-business-reviews-server) - One instance hosted on `wpbusinessreviews.com`. Client plugin users authenticate through the Server plugin.

### How It Works

1. User initiates Facebook OAuth2 authentication by clicking `Connect to Facebook` within the WP Business Reviews Client plugin settings screen.
2. The Server plugin receives the request at `https://wpbusinessreviews.com/facebook-token/request/` and redirects the user to Facebook. The URL of the Client plugin settings screen is encoded in the URL so that the user can ultimately be redirected back to their site.
3. If the user is not logged in, they will be asked to log in to Facebook.
4. If the user has not given the app permissions, they will be asked for permissions.
5. After confirming permissions, Facebook redirects the user to `https://wpbusinessreviews.com/facebook-token/response/` where a long-lived user access token is generated (expires after 60 days).
6. The user access token populates a hidden form field and is sent back to the Client plugin using `POST` method.
7. The Client plugin stores the user access token in the WordPress database.
8. The Client plugin uses the user access token to generate permanent page access tokens, which are also stored in the WordPress database.

## Production Setup

See [production setup instructions](https://github.com/WordImpress/WP-Business-Reviews-Server/wiki/Production-Setup).

## Local Development

See [local development instructions](https://github.com/WordImpress/WP-Business-Reviews-Server/wiki/Local-Development).