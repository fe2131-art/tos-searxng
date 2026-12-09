# SearXNG for TOS 7 (TerraMaster App Center package)

A TOS 7 **Docker application package** for
[SearXNG](https://github.com/searxng/searxng)
— a free, open-source metasearch engine that combines
results from many external search engines without
tracking you — for TerraMaster NAS devices running
TOS 7.0+.

Single container, no external database. Packaged from
the official SearXNG container image,
`searxng/searxng:2026.12.6-410179429`. On first start
it generates its settings with a random secret key in
the TOS data folder.

## License

SearXNG is licensed under the **GNU Affero General
Public License v3.0**; see `upstream-LICENSE.txt`.

## First run

Open the app from the TOS desktop to reach the search
page. There is no authentication and the connection is
plain HTTP, so anyone reaching the port can use the
search. Use it only on a trusted LAN, never expose it
to the internet. Internet access is required, since
searches are sent to external search engines.

## Package contents

The submitted package
(`searxng-fe2131art.tar.gz`, one per
architecture) contains `config.ini`,
`docker-compose.yml`, `searxng-fe2131art.lang`
and `searxng-fe2131art.svg`. Run
`python3 build_packages.py` to rebuild both packages
deterministically; the resulting sha256 values match
the submitted release assets.

## Links

- Upstream: https://github.com/searxng/searxng
- Official site: https://searxng.org/
