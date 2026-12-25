# RECONNAISSANCE LOG

Passive OSINT Against a Public University Domain

VAPT Practice Project, Day 2

Target: aditya.ac.in    |    Date: 23 December 2026

## 1. Document Control

| Field | Detail |
|---|---|
| Project | VAPT Practice Project |
| Day | Day 2, OSINT and Passive Reconnaissance |
| Document | Passive reconnaissance log (passive_recon_log) |
| Target | aditya.ac.in, the public domain of Aditya University |
| Activity | Passive open-source intelligence only |
| Date of activity | 23 December 2026 |
| Tester | Mansur Hussain Syed |
| Related document | Rules of Engagement, roe_document.pdf (Day 1) |
| Classification | Coursework, internal |

## 2. Purpose

This document records the passive reconnaissance carried out on Day 2 of the VAPT practice project against aditya.ac.in. The aim was to collect what is already public about the domain before any testing: its registration record, the hostnames that appear in public certificate logs, and the documents the search engines have indexed.

Nothing was sent to any host in aditya.ac.in. Every query went to a third party: a search engine, a registry, or a certificate transparency log. No port was scanned, no page on a university server was requested, and no file was downloaded from the domain.

## 3. Basis and Scope

Basis. The activity used public records only, so no testing permission was required for it. The Rules of Engagement from Day 1 authorises testing of the isolated labnet segment and the two virtual machines in it, and nothing else. It does not cover the university's internet-facing systems. Any active work against aditya.ac.in would need written authorisation from the university first, and is out of scope for this project until that authorisation exists.

**In scope**

- the domain aditya.ac.in and its public registration record.
- public search indexes and the documents they return for the domain.
- public certificate transparency logs for the domain.

**Out of scope**

- port scanning, service probing or any request sent to a host in aditya.ac.in.
- login attempts or any form of authentication against a university service.
- DNS zone transfer, brute force or any enumeration that queries the domain's own servers.
- email harvesting from leaked data sets, social engineering, or any handling of personal data.
- any action against a third-party domain that appears in the results.

## 4. Method and Tools

Five steps were run from the Kali virtual machine on 23 December 2026. The machine sits on the isolated labnet segment, which has no route to the internet, so a second network adapter set to NAT was added to it before the online steps could run. The commands below are the ones actually used in the session.

| Step | Tool | Command or query |
|---|---|---|
| 1 | Bing, in a web browser | site:aditya.ac.in filetype:pdf |
| 2 | whois | whois aditya.ac.in |
| 3 | theHarvester 4.10.1 | theHarvester -d aditya.ac.in -b duckduckgo -l 200 (repeated with -b bing and -b brave) |
| 4 | dnsrecon | dnsrecon -d aditya.ac.in -t std |
| 5 | curl and jq | curl -s "https://crt.sh/?q=%25.aditya.ac.in&output=json" | jq -r '.[].name_value' | sort -u |

## 5. Results

### 5.1 Search engine dork

The query site:aditya.ac.in filetype:pdf returned about 34,000 results on Bing. The pages reviewed in the session included NAAC accreditation documents and other documents the university publishes as PDFs. The number is Bing's estimate of its indexed set for the domain. It is not a count of files on the server, and only the first pages of results were reviewed.

### 5.2 WHOIS

whois aditya.ac.in returned the registration record for the domain.

| Field | Value |
|---|---|
| Domain | aditya.ac.in |
| IP address | 172.104.53.222 |
| Registrar | ERNET India |
| Record last updated | 23 December 2026 |
| Query date | 23 December 2026 |

### 5.3 theHarvester

theHarvester 4.10.1 was run against the domain with three search sources. Each one failed for a different reason:

- **duckduckgo:** the source module raised an exception and returned nothing.
- **bing:** the module completed but returned no results.
- **brave:** the module refused to run because Brave Search requires a paid API key.

No IP addresses, email addresses, hostnames or subdomains were harvested. This is a limitation of the tool in this version, not a finding about the target. The sources it depends on were unavailable, so the run says nothing about what the university does or does not expose.

### 5.4 dnsrecon

dnsrecon -d aditya.ac.in -t std started but had not returned output by the end of the session. It stalls on the slower lookups. The step was left incomplete, no DNS records from it are recorded here, and it is listed for a re-run in Section 8.

### 5.5 Certificate transparency

The crt.sh query returned the names that appear in public certificate logs for the domain. The list below is the sorted, de-duplicated output as it printed. The capture is cut off at the bottom of the terminal window: the last line is only partly visible and the list continues past it.

| No. | Name as printed | No. | Name as printed |
|---|---|---|---|
| 1 | abhyas.aditya.ac.in | 12 | cbsesat.aditya.ac.in |
| 2 | adapt.aditya.ac.in | 13 | chat.aditya.ac.in |
| 3 | adckkd.aditya.ac.in | 14 | classmate.aditya.ac.in |
| 4 | *.aditya.ac.in | 15 | devteam.aditya.ac.in |
| 5 | aditya.ac.in | 16 | digival.aditya.ac.in |
| 6 | alumni.aditya.ac.in | 17 | dr.aditya.ac.in |
| 7 | amra.aditya.ac.in | 18 | fb.aditya.ac.in |
| 8 | analysis.aditya.ac.in | 19 | headlines.aditya.ac.in |
| 9 | apis.aditya.ac.in | 20 | helix.aditya.ac.in |
| 10 | apparatus.aditya.ac.in | 21 | international.aditya.ac.in |
| 11 | cb.aditya.ac.in | 22 | intl.aditya.ac.in (partly cut off in the capture) |

Twenty-one names are fully legible and the twenty-second is cut at the edge of the screen. The wildcard entry and the bare domain are certificate log entries rather than hostnames in their own right. The complete list is longer and should be captured to a file rather than read off the screen.

## 6. Tools and Limitations

- **theHarvester:** version 4.10.1 could not use any of its three free search sources. DuckDuckGo threw an exception, Bing returned nothing, and Brave requires a paid API key, so the harvesting step produced no data.
- **dnsrecon:** the run did not finish inside the session, so the DNS records step is open and no record from it is used in the findings.
- **crt.sh:** certificate transparency covers only names that were issued a certificate. The log can also include names that are no longer live, wildcard entries and duplicates.
- **Bing:** the result count is an estimate of indexed pages. It does not show how many files the university publishes, or which of them are still online.
- **Environment:** jq was not installed on the Kali machine when the session started. It was installed before the crt.sh output could be parsed.
- **Environment:** the Kali machine had no internet access on the isolated segment. A second adapter set to NAT was added so the online steps could run at all.

## 7. Findings Summary

1. The domain is registered through ERNET India and its record lists the IP address 172.104.53.222. The record was last updated on the day of the activity.

2. Twenty-two names appear in the certificate transparency capture and the list continues past the screen, so the name space in use is wider than the main website alone.

3. The names suggest a set of separate services. Alumni, chat, classmate, headlines and international or intl look student and public facing. devteam and apis look like a development host and an interface host. Analysis, digival, helix, apparatus, amra, abhyas, adapt, adckkd, cb and cbsesat cannot be identified from the name alone. This is a reading of the names only: no host was contacted, so none of it is confirmed.

4. Bing has indexed published PDFs from the domain, including NAAC accreditation documents. Published documents are not a vulnerability in themselves. What matters is what their metadata and content reveal, which is a review for a later day.

5. No email addresses, employee names or IP ranges were collected, because the harvesting step produced nothing. The Day 2 picture is host-based only.

6. The practical result for the project is the size of the inventory. The names to check are more than the main site, and devteam, apis and analysis are the three that would be worth a closer look once active testing is authorised.

## 8. Next Steps

- **Complete the open step:** re-run dnsrecon with a longer timeout and record the A, NS, MX and TXT records.
- **Retry the harvest:** re-run theHarvester with a working source or with a Brave API key and record whatever it returns.
- **Capture the full list:** run the crt.sh query again and save the full list to a file, so nothing is lost at the edge of the screen.
- **Document review:** review the indexed PDFs for metadata such as author names, software and versions, and internal paths. This stays passive.
- **Hold the active step:** resolving the collected hostnames and recording which ones answer is an active step against university systems. It needs written authorisation first, and it sits outside both the Day 1 Rules of Engagement and this document.

## 9. Evidence and Artefacts

The subdomain list was produced with:

```
curl -s "https://crt.sh/?q=%25.aditya.ac.in&output=json" | jq -r '.[].name_value' | sort -u
```

- the output was saved on the Kali machine as day2-subdomains.txt.
- terminal screenshots for each step are kept with the Day 2 material in the lab log.
- no file was downloaded from any aditya.ac.in host and no request was sent to one.

## 10. Sign-off

Recorded by the tester named below on the date shown. The entries are what the tools returned in the session. Where a step failed or did not finish, it is recorded as such rather than left out.

**Tester**

**Name:** Mansur Hussain Syed

**Signature:**

![Signature: Mansur Hussain Syed](signature_mansur_hussain_syed.png)

**Date:** 23 December 2026
