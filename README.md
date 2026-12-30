# Pretender blocklist

A small list of server names for Pi-hole and other DNS blockers: trackers, ads, error reporting, and a few names tied to hacked websites. They are names that a browser met on popular websites and that a Pi-hole with about 50 common lists still let through.

## Use it

In Pi-hole, add this address under Lists, then update gravity:

```
https://raw.githubusercontent.com/yokomohoyo/pretender-blocklist/main/domains.txt
```

The list has one name per line. Only the exact names are blocked, not their subdomains.

## How names get here

An automated browser opens public websites and records which servers they contact. A script scores each server, for example by how many of its requests look like tracking. The candidates are then sorted with the help of an AI, and a person approves what goes on the list.

Names that robot checks, sign-ins, payments, cookie notices, videos or forms seem to need are left out on purpose. Websites have not been tested with every name blocked, so something may still break.

A name on this list is not proof of wrongdoing. Some belong to ordinary companies, and a hacked website's owner may be a victim.

## Mistakes

If a name breaks a website or does not belong here, please open an issue with the name and what stopped working.

## License

MIT, see [LICENSE](LICENSE).
