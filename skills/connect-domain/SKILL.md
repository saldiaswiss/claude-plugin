---
name: connect-domain
description: "Connects a domain to a website on saldia hosting end to end: assigns the domain to the website, tells the user exactly which DNS record to set at their DNS provider without touching mail or verification records, and checks DNS and SSL until the domain serves the site over HTTPS. Handles apex domains, www, subdomains, domains whose DNS is hosted at saldia and moving a site from its preview link to the real domain. Triggers: connect my domain, point my domain to my site, use my own domain, go live on example.ch, add a subdomain, my domain does not work yet, Domain verbinden, Domain aufschalten, eigene Domain verwenden."
---

# Connect a domain

Get a domain serving a saldia website over HTTPS. The rule that matters most: records that
already work — `MX`, SPF, DKIM, DMARC and verification `TXT` records — must survive. The website
only needs one record for the web name.

All tools are on the `saldia` MCP server. `assign_domain` needs the permission "May also make changes"
from the sign-in.

## 1. Gather the facts (read only)

1. Website: `list_hostings`, then `list_websites` (or `.saldia/site.json` from an earlier deploy).
   `get_website` lists the domains already on it.
2. The domain in saldia: `list_domains` for the hosting. Note for the domain, if present:
   `dns_status`, `ssl_status`, `connection_method`, the CNAME target and the website it belongs
   to. A domain that belongs to another website or is a redirect: stop and ask the user.
3. Live DNS, to know what must be kept and who runs DNS:

   ```bash
   dig +short NS example.ch
   dig +short A example.ch; dig +short CNAME www.example.ch
   dig +short MX example.ch; dig +short TXT example.ch
   ```

4. DNS hosted at saldia (the zone shows up in `list_dns_records`): read its records. saldia
   manages that zone; `assign_domain` sets the website record. Other records (mail, verification
   TXT) can be changed with `create_dns_record`, `update_dns_record` and `delete_dns_record`, one
   confirmed change at a time, using the `id` from `list_dns_records`. Records with
   `"editable": false` are saldia's (redirects, panel addresses, the website records of a domain
   bought through saldia): leave them.

## 2. Assign the domain

State what will happen ("example.ch will show website `shop` on WH-450") and get a yes. Then
`assign_domain` with `hosting`, `website_id` and `domain` (without `https://`, without a path).

- Apex domain (`example.ch`): `www.example.ch` is included and redirects to `example.ch`.
- Subdomain (`shop.example.ch`): assign it as it is. Do not assign `www` separately.
- The answer carries the DNS instruction and the domain's status. The domain is now on the
  website; until DNS points to saldia it does not serve the site.

## 3. DNS at the user's provider

The website record is a `CNAME` to `cdn.saldia.ch`:

| Name | Type | Value |
|---|---|---|
| `www` (and the subdomain itself, e.g. `shop`) | CNAME | `cdn.saldia.ch` |
| `@` (apex) | CNAME / ALIAS / ANAME | `cdn.saldia.ch` |

- An apex `CNAME` only works where the provider supports CNAME flattening or ALIAS records
  (e.g. Cloudflare, many modern DNS hosts). If the provider cannot, the options are: move the
  zone's DNS to saldia (ask support@saldia.ch), or use only `www` and let the provider redirect
  the apex to `www`. Never invent an IP address for the apex.
- The record replaces only the existing `A`/`AAAA`/`CNAME` of that one name. Tell the user
  explicitly to leave `MX`, `TXT` (SPF, DKIM, DMARC, site verifications), `SRV` and all other
  names alone.
- A `CAA` record that does not allow the certificate authorities used by Cloudflare can block
  SSL. If `dig +short CAA example.ch` returns entries, mention it.
- You cannot change DNS at a third-party provider. Give the user the exact record, and the
  provider's usual menu name if you know it.

## 4. Wait for DNS and SSL

- `list_domains` shows `dns_status` and `ssl_status`. Both become `active` once DNS points to
  `cdn.saldia.ch`; SSL is issued automatically, there is nothing to install.
- Check with `dig +short CNAME www.example.ch` (or `dig +short example.ch` — behind flattening it
  returns Cloudflare addresses). Propagation usually takes minutes, sometimes hours. Check a few
  times, then report what is pending and the command to check again instead of polling for long.

## 5. Verify

```bash
curl -sSI https://example.ch/ | head -5
curl -sSI http://example.ch/ | grep -i -E "^(HTTP|location)"
curl -sSI https://www.example.ch/ | grep -i -E "^(HTTP|location)"
dig +short MX example.ch
```

Done when HTTPS answers `200` with the site, HTTP and `www` redirect to `https://example.ch/`,
and `MX` still matches step 1.

## Moving from a preview link to the real domain

Assigning the domain does not remove the preview link; both work. A CMS that stores its own URL
(WordPress: `siteurl`/`home`) must be switched to the new domain in its settings, otherwise it
redirects back to the old address.

## When it does not work

- `dns_status` stays pending: the record points somewhere else or has a typo. Compare the `dig`
  output with `cdn.saldia.ch`.
- The browser shows an empty response or a connection reset: the domain reaches saldia but is not
  on this website. Check `get_website` aliases and assign it.
- SSL pending for long while DNS is right: check `CAA`, then contact support@saldia.ch.
- For deeper analysis use the `troubleshoot-website` skill.
