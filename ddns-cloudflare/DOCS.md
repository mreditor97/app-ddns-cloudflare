# Home Assistant App: Cloudflare Dynamic DNS Updater

This app keeps DNS records hosted on [Cloudflare][cloudflare] pointed at the
public IP address of your home network. It runs
[cloudflare-ddns][cloudflare-ddns] by Timothy Miller as its engine.

## Installation

1. Navigate in your Home Assistant front-end to **Settings** -> **Apps**.
2. Find the "Cloudflare Dynamic DNS Updater" app and click it.
3. Click on the "INSTALL" button.

## How to use

1. In the Cloudflare dashboard go to [**My Profile › API Tokens**][cf-tokens],
   choose **Create Token**, then **Create Custom Token**, and grant:
   - **Zone › DNS › Edit**
   - **Zone › Zone › Read**

   Under **Zone Resources**, include only the zones you want to update.

2. In the app configuration, paste the token into `api_token` and list the
   domain names to keep up to date under `domains`.
3. Start the app and check the log. The first update runs straight away.

## Configuration

Example app configuration:

```yaml
api_token: your-cloudflare-api-token
domains:
  - home.example.com
  - vpn.example.com
ipv4_provider: cloudflare.trace
ipv6_provider: none
update_interval: 300
ttl: 1
proxied: "false"
record_comment: Managed by the Home Assistant Cloudflare DDNS app
delete_on_stop: false
notifications: []
```

In this example, the app keeps an A record for `home.example.com` and
`vpn.example.com` set to your current public IPv4 address, checking every 5
minutes. Records that don't exist yet are created.

### Option: `api_token`

A Cloudflare API token with the permissions listed above. The Global API Key
and account email that earlier versions of this app used are not supported.

### Option: `domains`

The fully qualified domain names to keep up to date, for example
`home.example.com`. Each one gets an A record when IPv4 is on and an AAAA
record when IPv6 is on. Only A and AAAA records of these names are changed:
other records, such as TXT, MX or CNAME, are never touched.

### Option: `ipv4_provider` and `ipv6_provider`

How the public IP address is found:

- `cloudflare.trace` (IPv4 default): asks Cloudflare's trace endpoint.
- `cloudflare.trace:<URL>`: the same, with a custom trace URL.
- `cloudflare.doh`: asks Cloudflare's DNS over HTTPS service.
- `ipify`: asks [ipify](https://www.ipify.org/).
- `url:<URL>`: fetches the address from a URL of your choice, for example
  `url:https://ipv4.text.wtfismyip.com`.
- `literal:<address>`: uses a fixed address.
- `none` (IPv6 default): turns the address family off, so no records of that
  type are managed.

IPv6 is off by default. Set `ipv6_provider` to `cloudflare.trace` to manage
AAAA records as well, once your network has working IPv6.

If an address can't be found, for example because the internet connection is
down, the update is skipped and the existing records are kept.

### Option: `update_interval`

Seconds between IP address checks, from 30 to 86400. Default 300 (5 minutes).
Each update after the first is delayed by a small random amount, so that many
installations don't all call Cloudflare at once.

### Option: `ttl`

The TTL of the records in seconds, from 30 to 86400. Values below 30, such as
the default 1, mean automatic.

### Option: `proxied`

Whether the records go through the Cloudflare proxy (the orange cloud):

- `false` (default) or `true` for all domains.
- An expression to choose per domain: `is(home.example.com)` matches that
  domain, `sub(example.com)` matches its subdomains, and they can be combined
  with `!`, `&&` and `||`, for example `is(home.example.com) || sub(lab.example.com)`.

An invalid expression stops the app at start rather than turning the proxy
off.

### Option: `record_comment` (optional)

The comment set on the records this app creates or updates.

### Option: `managed_records_comment_regex` (optional)

When set, only records whose comment matches this regular expression are
managed, so the app can share a zone with records you manage by hand or with
other tools. Leave empty to manage every A and AAAA record of the listed
domains.

### Option: `delete_on_stop`

When `true`, the managed records are deleted when the app stops.

### Option: `detection_timeout` and `update_timeout` (optional)

Seconds to wait for the IP address detection (default 5) and for each
Cloudflare API request (default 30).

### Option: `notifications` (optional)

[Shoutrrr][shoutrrr] URLs to notify when a record changes or an update fails,
for example `discord://token@webhook-id` or `telegram://bot-token@telegram?chats=chat-id`.
See the [cloudflare-ddns documentation][cloudflare-ddns] for the services it
supports.

### Option: `healthchecks` and `uptimekuma` (optional)

A [Healthchecks.io][healthchecks] ping URL or an [Uptime Kuma][uptime-kuma]
push URL, called after each update with its success or failure.

## HTTPS certificates

This app no longer creates Let's Encrypt certificates. Use the official
**Let's Encrypt** app instead, with the `dns-cloudflare` provider and a
Cloudflare API token that has the **Zone › DNS › Edit** permission. It writes
`fullchain.pem` and `privkey.pem` to `/ssl`, so an [HTTP integration][http-integration]
configuration that used the certificates from earlier versions of this app
keeps working.

## Upgrading from earlier versions

This version replaces the app's own scripts with cloudflare-ddns, and its
options have changed:

- `email` and `secret` (Global API Key) are replaced by `api_token`.
- `domain` and `hostname` are replaced by `domains`, which takes the full
  name, for example `my-hostname.my-cloudflare-domain.com`.
- `ipv4` and `ipv6` are replaced by `ipv4_provider` and `ipv6_provider`.
- `scan_interval` is renamed `update_interval`.
- `comment` is renamed `record_comment`.
- `lets_encrypt` is removed, see [HTTPS certificates](#https-certificates).

Earlier versions always created an AAAA record. With IPv6 off it is left as it
is, so delete it in the Cloudflare dashboard if you don't want it.

## Licence

The app is released under the MIT licence. The app image includes
[cloudflare-ddns][cloudflare-ddns], which is released under the GPL-3.0
licence, and whose source code is available from its repository.

[cloudflare]: https://www.cloudflare.com
[cloudflare-ddns]: https://github.com/timothymiller/cloudflare-ddns
[cf-tokens]: https://dash.cloudflare.com/profile/api-tokens
[shoutrrr]: https://containrrr.dev/shoutrrr/
[healthchecks]: https://healthchecks.io
[uptime-kuma]: https://github.com/louislam/uptime-kuma
[http-integration]: https://www.home-assistant.io/integrations/http/
