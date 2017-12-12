The [WP Business Reviews Server plugin](https://github.com/wordimpress/wp-business-reviews-server) provides authentication for platforms in the [WP Business Reviews Client plugin](https://github.com/wordimpress/wp-business-reviews). At this time, Facebook (OAuth2) is the only platform that requires server-side authentication. Other platforms are able to authenticate within the Client plugin.

## How the Client-Server Relationship Works

- [WP Business Reviews Client plugin](https://github.com/wordimpress/wp-business-reviews) - Many instances hosted on users' WordPress sites.
- [WP Business Reviews Server plugin](https://github.com/wordimpress/wp-business-reviews-server) - One instance hosted on `wpbusinessreviews.com`. Client plugin users authenticate through the Server plugin.

The Server plugin acts as an intermediary between the Client and Facebook. The Server plugin makes the token request, receives it, and sends it back to the Client.

## Production Setup

See [production setup instructions](https://github.com/WordImpress/WP-Business-Reviews-Server/wiki/Production-Setup).

## Local Development

See [local development instructions](https://github.com/WordImpress/WP-Business-Reviews-Server/wiki/Local-Development).