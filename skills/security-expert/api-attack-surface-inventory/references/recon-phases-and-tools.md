# Recon phases and tools

The working material behind `api-attack-surface-inventory`. Discovery against a live
system needs authorisation; the same phases applied to your own deployment are a
self-audit.

## Passive recon

Collect from secondhand sources — no requests to the target.

**Phase one: cast a wide net.** Learn what the API is for, who uses it, and where it
lives. Search engines, API directories, DNS mapping and public repositories all
contribute.

**Phase two: adapt and focus.** Take what phase one returned and narrow: more specific
queries, combinations of findings, targeted repository and paste searches.

**Phase three: document the attack surface.** Record every interesting finding with
evidence, and keep a task list to return to during testing. Reconnaissance that is
not written down is reconnaissance that gets repeated.

Useful sources:

| Source | What it gives |
|---|---|
| Search engines | Documentation, exposed keys, directory listings, indexed endpoints |
| API directories | Endpoints, versions, SDKs, changelogs, business purpose |
| DNS mapping | Hosts related to the domain, and how they connect |
| Public repositories | Source, SDKs, configuration, committed secrets |
| Paste and leak search | Credentials and keys posted publicly |
| Mobile apps | Bundled endpoints, keys and client-side logic |

Search operators worth using: `intitle`, `inurl`, `filetype`, `site`, combined with
the target's domain. Queries that repeatedly find API material:

```
inurl:"/wp-json/wp/v2/users"
intitle:"index.of" intext:"api.txt"
inurl:"/includes/api/" intext:"index of /"
intitle:"index of" api_key OR "api key" OR apiKey -pool
```

Public collections of such queries exist; use them as a starting point rather than a
script.

## Active recon

Requests go to the target. Each phase narrows the next.

**Phase zero: opportunistic.** If a vulnerability appears at any point, follow it, then
return to the process.

**Phase one: detection scanning.** Find hosts, open ports, services and operating
systems. APIs run over HTTP or HTTPS, so anything serving those is a candidate. Let the
scan run in the background.

**Phase two: hands-on analysis.** Explore the application from three perspectives:

| Perspective | Questions |
|---|---|
| Guest | What can an anonymous visitor do? Is documentation public? Which actions are open? |
| Authenticated user | What opens up after login? Uploads? New sections? How does the app recognise a session? |
| Administrator | Where is the admin surface? What is in the page source? What is under development? |

Intercept the traffic while doing this. Requests the browser makes in the background
are the API.

**Phase three: targeted scanning.** Use what phase two found to focus scans on specific
paths, parameters and services. The process is not linear — return to earlier phases
whenever a scan finishes or a lead dead-ends.

## Endpoint discovery techniques

- Read the documentation and the specification, then import it into a request
  collection.
- Check `robots.txt`, sitemaps and the JavaScript bundles for paths.
- Watch the browser network panel while using the application normally.
- Crawl with a proxy that records every request.
- Brute-force URIs with an API-aware wordlist — generic web wordlists miss API paths
  and methods.
- Reverse engineer from captured traffic when nothing is documented.

Tooling, when authorised: Nmap for detection, a proxy for capture and replay, an
API-aware scanner for paths and methods, a crawler for linked surface, and a
specification importer for OpenAPI, Swagger, WSDL and GraphQL schemas.

## What to record

For every endpoint group: host, base path, version, methods, authentication
requirement, what it returns, whether it is documented, and who owns it.

For every discovery: the source, the evidence, and what it enables. A finding without
evidence is a rumour, and recon findings are the ones most likely to be challenged.
