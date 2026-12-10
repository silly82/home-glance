# Home Glance

Client page of the Home Glance Connect IQ watch app, served at https://silly82.github.io/home-glance/.

When the watch signs in to Home Assistant, it uses this URL as its OAuth `client_id`. Home Assistant fetches the page and finds `<link rel="redirect_uri" href="connectiq://oauth">`, which allows the sign-in to return to the Connect IQ phone app. The page holds no code and collects nothing.

MIT licensed.
