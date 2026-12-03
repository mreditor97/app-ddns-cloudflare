# Home Assistant App: Cloudflare Dynamic DNS Updater

Automatically keep your Cloudflare DNS records pointed at your home IP address.

[![Release][release-shield]][release]
![Supports aarch64 Architecture][aarch64-shield]
![Supports amd64 Architecture][amd64-shield]

## About

This app updates DNS records hosted on [Cloudflare][cloudflare] with the public IP address of your home network,
creating them when they don't exist yet. It runs [cloudflare-ddns][cloudflare-ddns] by Timothy Miller as its engine,
so all credit for the DNS updating goes to that project.

**You need a Cloudflare account and a Cloudflare API token before you can use this app.**

For HTTPS certificates, use the official Let's Encrypt app with its Cloudflare DNS challenge.

[release-shield]: https://img.shields.io/github/v/release/mreditor97/app-ddns-cloudflare?color=blue&include_prereleases
[release]: https://github.com/mreditor97/app-ddns-cloudflare/releases
[aarch64-shield]: https://img.shields.io/badge/aarch64-yes-green.svg
[amd64-shield]: https://img.shields.io/badge/amd64-yes-green.svg
[issue]: https://github.com/mreditor97/app-ddns-cloudflare/issues
[cloudflare]: https://www.cloudflare.com
[cloudflare-ddns]: https://github.com/timothymiller/cloudflare-ddns
