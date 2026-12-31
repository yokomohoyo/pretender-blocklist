# Pretender blocklist

Two small lists of server names for Pi-hole and other DNS blockers.

- [`domains.txt`](domains.txt): trackers, ads, error reporting, and a few names tied to hacked websites.
- [`attack-servers.txt`](attack-servers.txt): servers that attackers use on hacked websites.

A browser met the names in the first list on popular websites, and a Pi-hole with about 50 common lists still let them through.

## Use it

In Pi-hole, add one or both addresses under Lists, then update gravity:

```
https://raw.githubusercontent.com/yokomohoyo/pretender-blocklist/main/domains.txt
https://raw.githubusercontent.com/yokomohoyo/pretender-blocklist/main/attack-servers.txt
```

`domains.txt` has one name per line and blocks only those exact names. `attack-servers.txt` uses the Adblock style (`||name^`) and also blocks every subdomain, so it needs a blocker that reads that style, such as Pi-hole 6 or AdGuard Home.

## How names get into `domains.txt`

An automated browser opens public websites and records which servers they contact. A script scores each server, for example by how many of its requests look like tracking. The candidates are then sorted with the help of an AI, and a person approves what goes on the list.

Names that robot checks, sign-ins, payments, cookie notices, videos or forms seem to need are left out on purpose. Websites have not been tested with every name blocked, so something may still break.

A name on this list is not proof of wrongdoing. Some belong to ordinary companies, and a hacked website's owner may be a victim.

## Where the attack servers come from

Every server in `attack-servers.txt` was contacted by at least one public website in our crawl of December 2026, and is named in a published report:

- 40 are on [VigilWP's list of hackers' addresses found in websites](https://vigilwp.ca/en/website-attacks/addresses), which VigilWP offers as free to use. Thank you to VigilWP.
- `cloudfff.com`, `scriptcachehub.com` and `weifile.rest` are named in [reports on attacks against iPhones](https://cybersecuritynews.com/steal-data-from-iphones/).
- `qqqtan.com` is described in [an analysis by RADICL](https://radicl.com/resources/trojanized-jquery-on-a-compromised-storefront-runs-operator-pushed-javascript-over-a-websocket-1).

Attackers change servers often, so this list ages quickly. The hacked websites are not named here.

## Mistakes

If a name breaks a website or does not belong here, please open an issue with the name and what stopped working.

## License

MIT, see [LICENSE](LICENSE).
