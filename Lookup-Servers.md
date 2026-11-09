# Lookup Servers

Domain Monitor asks each registry about a domain over RDAP or WHOIS. Which server to ask comes from the **TLD Registry**, which is filled from IANA's lists. Some registries run a server that IANA does not list, and a few are not listed at all. For those, you add the server yourself. This page explains how, and lists the servers that are known to work.

Nothing on this page is built into the app: the servers live in your TLD Registry, so you can add, change or remove them at any time.

## When you need this

A domain shows **Error**, and its page says **Registration data could not be read** with one of these reasons:

| Reason on the domain page | What it means |
|---|---|
| `No WHOIS or RDAP server is known for .xx: IANA lists none.` | IANA has no server for the TLD. Check the table below. |
| `whois.example answered: "Requests of this client are not permitted..."` | The registry refuses WHOIS queries. It may offer RDAP instead: check the table below. |
| `IANA does not list the TLD .xx.` | The TLD does not exist, or the domain name has a typo. |

A domain without a working server can still be monitored. Set its expiration date by hand (**Edit** → **Manual Expiration Date**) and you keep getting expiry reminders. DNS and SSL monitoring do not depend on the lookup.

## Add a server by hand

You need to be signed in as an administrator.

1. Open **TLD Registry**.
2. Search for the TLD.
   - **It is listed:** click **View**, then **Edit** on the **RDAP Servers** card or the **WHOIS Server** card.
   - **It is not listed:** click **Create TLD**, enter the TLD and the servers from the table below.
3. Open the domain and click **Refresh WHOIS**, or wait for the next scheduled check.

Good to know:

- **RDAP is asked first.** WHOIS is asked when RDAP fails or gives no expiration date. Where the table lists both, add both.
- **Second-level zones get their own entry.** For `example.co.za` the app looks for an entry named `.co.za` before it looks for `.za`. Create the TLD as `.co.za`.
- **IANA imports leave your servers alone**, as long as IANA lists none for that TLD. If IANA starts listing one, the next import replaces yours with IANA's.

## Add all of them at once

Save the block below as `lookup-servers.csv`, then use **TLD Registry** → **Import**. Entries that already exist are updated, and their other fields are kept.

```csv
tld,whois_server,rdap_servers
.de,whois.denic.de,https://rdap.denic.de/
.ch,,https://rdap.nic.ch/
.li,,https://rdap.nic.li/
.bz,whois.identitydigital.services,https://rdap.identitydigital.services/rdap/
.lc,whois.identitydigital.services,https://rdap.identitydigital.services/rdap/
.cd,whois.nic.cd,
.et,whois.ethiotelecom.et,
.ga,whois.nic.ga,https://rdap.nic.ga/
.kw,whois.nic.kw,
.ps,whois.registry.ps,
.sl,whois.nic.sl,
.co.za,whois.registry.net.za,
.org.za,whois.registry.net.za,
.net.za,whois.registry.net.za,
.web.za,whois.registry.net.za,
```

## Known servers

Each entry was checked with a registered and an unregistered name in November 2026.

| TLD | RDAP server | WHOIS server | Notes |
|---|---|---|---|
| `.ch` | `https://rdap.nic.ch/` | | The registry's WHOIS refuses queries, so without this entry every .ch domain shows Error. No expiration date is published. |
| `.li` | `https://rdap.nic.li/` | | Same registry as .ch. |
| `.de` | `https://rdap.denic.de/` | `whois.denic.de` (listed by IANA) | Optional. Without the RDAP server, .de domains still show Active or Available, but without their nameservers. No expiration date is published. |
| `.bz` | `https://rdap.identitydigital.services/rdap/` | `whois.identitydigital.services` | |
| `.lc` | `https://rdap.identitydigital.services/rdap/` | `whois.identitydigital.services` | |
| `.ga` | `https://rdap.nic.ga/` | `whois.nic.ga` | Add both: unregistered names are read from the WHOIS answer. |
| `.cd` | | `whois.nic.cd` | |
| `.et` | | `whois.ethiotelecom.et` | |
| `.kw` | | `whois.nic.kw` | |
| `.ps` | | `whois.registry.ps` | |
| `.sl` | | `whois.nic.sl` | |
| `.co.za` | | `whois.registry.net.za` | One entry for each zone. |
| `.org.za` | | `whois.registry.net.za` | |
| `.net.za` | | `whois.registry.net.za` | |
| `.web.za` | | `whois.registry.net.za` | |

## TLDs without a public lookup server

For these TLDs IANA lists no server, and none was found in November 2026. Most of these registries offer a lookup on their website only. Set the expiration date by hand.

`.al` `.ao` `.aq` `.az` `.ba` `.bb` `.bd` `.bs` `.bt` `.bv` `.cg` `.ck` `.cu` `.cw` `.cy` `.dj` `.eg` `.er` `.fk` `.gb` `.gm` `.gr` `.gt` `.gu` `.gw` `.jm` `.kh` `.km` `.kp` `.lk` `.lr` `.mh` `.mil` `.mp` `.mt` `.mv` `.ne` `.ni` `.np` `.nr` `.pa` `.ph` `.py` `.sj` `.sv` `.sz` `.tj` `.tt` `.va` `.vn` `.zw`

The same goes for `.za` outside the four zones above, and for ten internationalised TLDs of these registries.

If you know a server for one of them, see "Add an entry to this page" below.

## Other registries with limits

| TLD | Limit |
|---|---|
| `.es` | WHOIS answers only IP addresses the registry has authorised. The registry's message says how to request access. |
| `.bo` | Registered names are read. An unregistered name shows Error: the registry answers with one line about itself. |
| `.gq` | The registry's server knows no domains at the moment. |
| `.lu`, `.im` | Strict query limits. A check that hits the limit is tried again, and an active domain keeps its status and data. |

## Add an entry to this page

1. Find the registry's server, for example on its website or with `whois -h whois.iana.org xx`.
2. Add it in your own TLD Registry.
3. Open **Tools** → **WHOIS Lookup** and look up one registered name and one made-up name. The registered one should come back with data, the made-up one as not registered.
4. Add a row to the table above with the TLD, the server and the month you checked it.
