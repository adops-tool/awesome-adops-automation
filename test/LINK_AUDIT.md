# Link Audit: Uncertain and Questionable Links

This file lists README links that were **not confirmed dead** but have one or more issues that a maintainer or reader should know about. Links are kept in `README.md` unless they are confirmed broken (no response, 404/410, or DNS failure).

- **Audit date:** 2026-12-24
- **Scope:** all 213 entries in `README.md` (142 GitHub URLs, 82 non-GitHub URLs, plus badges and shields).
- **Method:**
  - GitHub URLs: HTTP status checked with `curl` (141 returned 200; `kikiavalon/adtraffic` returned 404 and was removed in PR #9).
  - Non-GitHub URLs: fetched with a page-retrieval tool (HTTP status and page content). All 82 were fetched. 80 returned page content, 2 returned HTTP 403.
- **Result:** no link was confirmed dead in this audit, so no entries were removed.

A status of 200 or readable content does not prove that a description is accurate. Notes about content accuracy are included below where they were observed.

## 1. HTTP 403 (access blocked; cannot confirm)

These pages refused automated access. This is most likely bot protection, not a dead link. They are kept.

| Entry in README | URL | Observation |
| --- | --- | --- |
| X Ads API analytics | https://docs.x.com/x-ads-api/analytics | HTTP 403 to automated fetch. Re-check from a browser. |
| r/adops | https://www.reddit.com/r/adops/ | HTTP 403 to automated fetch. Reddit commonly blocks scripted access. The link is a community, not a tool. |

## 2. Redirected URLs (link works, but the address has changed)

The README links still resolve, but the final page is at a different address. Consider updating the link to the final URL in a separate change.

| Entry in README | README URL | Final URL observed |
| --- | --- | --- |
| Awesome badge (header) | https://awesome.re | https://github.com/sindresorhus/awesome |
| Google Ads Developer Blog | https://ads-developers.googleblog.com/ | Google Advertising and Measurement developer blog |
| Spotify Ads API | https://developer.spotify.com/documentation/ads-api | https://developer.spotify.com/business/documentation/ads-api |
| Spotify Ads MCP | https://developer.spotify.com/documentation/ads-api/agents | https://developer.spotify.com/business/documentation/ads-api/agents |
| Google Ad Manager REST API beta | https://developers.google.com/ad-manager/api/beta/getting-started | https://developers.google.com/ad-manager/api/getting-started |
| Google Ad Manager test networks | https://developers.google.com/ad-manager/api/environments | https://developers.google.com/ad-manager/api/soap/environments |

## 3. Content and accuracy notes (link works; description may need review)

| Entry in README | URL | Observation |
| --- | --- | --- |
| Google Ad Manager SOAP API | https://developers.google.com/ad-manager/api/start | The page states that the SOAP API is deprecated, with shutdown before March 1, 2028. The description does not mention this. |
| Google Ad Manager test networks | https://developers.google.com/ad-manager/api/environments | Page is for the SOAP API. Its scope may be out of date after the deprecation. |
| Microsoft Monetize/Curate MCP | https://learn.microsoft.com/en-us/xandr/monetize/mcp-getting-started | The README describes a "read-only alpha" server. The page describes more capabilities, including alpha deal creation for selected members and a closed-beta Planner. Check the description. |
| LinkedIn Conversions API | https://learn.microsoft.com/en-us/linkedin/marketing/integrations/ads-reporting/conversions-api | LinkedIn notes that Marketing API version 202601 is sunset on January 15, 2027. |
| LinkedIn Marketing APIs | https://learn.microsoft.com/en-us/linkedin/marketing/integrations/ads/ads-overview | Same LinkedIn version sunset notice as above. |
| Microsoft Learn pages (LinkedIn, Monetize) | learn.microsoft.com links | Pages display an "Access to this page requires authorization" banner. The content was still returned. |
| AdMonsters | https://www.admonsters.com/ | The site states that AdMonsters is joining AdExchanger and that content is being unified on adexchanger.com. The site may be merged or sunset. Check before relying on it. |
| Airbyte source catalog | https://docs.airbyte.com/integrations/sources | The page returned only the text "Loading sources...". The connector list is rendered by JavaScript and was not visible to the fetch tool. |
| Pinterest API v5 introduction | https://developers.pinterest.com/docs/api/v5/introduction/ | The page returned a short reference summary, not full docs. |
| Yahoo DSP MCP | https://help.yahooinc.com/dsp-api/docs/yahoo-dsp-mcp-server | Requires a Yahoo DSP account with a role on the seat; not usable without access. |
| Spotify Ads MCP | https://developer.spotify.com/documentation/ads-api/agents | Closed beta; requires account-team approval (already noted in the README). |
| AdButler Self-Serve API | https://www.adbutler.com/help/article/v1-self-serve-flow | Requires the API add-on and the Self-Service Marketplace add-on (already noted in the README). |

## 4. Tool limitations during the audit

- The sandbox could not reach some non-GitHub hosts with `curl` (DNS or connection failures returned no status). Those URLs were checked with the page-retrieval tool instead, so `curl` failures for those hosts are not evidence that a link is broken.
- Page retrieval confirms that a page responds with content. It does not confirm that the page is the correct or current document for the entry.

## Summary

| Category | Count |
| --- | --- |
| Confirmed dead (removed) | 0 in this audit (1 earlier, in PR #9) |
| HTTP 403 (kept) | 2 |
| Redirected (kept, link works) | 6 |
| Content or accuracy notes (kept) | 11 |

To update this file, add new findings under the matching section and update the audit date and summary.
