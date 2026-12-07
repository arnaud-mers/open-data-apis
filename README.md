# Open data APIs

45 ready-to-use data APIs, each one an [Apify](https://apify.com) Actor: official open data (fuel prices, company registers, recalls, tenders, clinical trials), public job boards, and website, SEO and email checks. Every row cites its source and licence; no personal data.

Run them from the Apify Console with no code, or call them as an API: create a free Apify account (it comes with monthly free credit), copy your API token, and paste the `curl` line under any tool. Results come back as JSON; CSV and Excel are one click away in the Console.

## Contents

- [Company and lead data](#company-and-lead-data)
- [Jobs and hiring](#jobs-and-hiring)
- [Websites, SEO and AI](#websites-seo-and-ai)
- [Open data and lookups](#open-data-and-lookups)

## Company and lead data

### [Company Contact Finder: Emails, Phones & Social Links](https://apify.com/arnaud437/company-contact-finder)

Give company websites, get public contact details: generic emails (contact@, info@), landlines, social pages, town. No personal data, robots.txt respected.

Price: **$4.00 per 1,000 websites scanned** (pay per result, error rows are free).

<details><summary>Input example and API call</summary>

```json
{
  "websites": ["https://apify.com", "gandi.net"],
  "maxPagesPerSite": 4
}
```

```bash
curl -X POST "https://api.apify.com/v2/acts/arnaud437~company-contact-finder/run-sync-get-dataset-items?token=$APIFY_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"websites":["https://apify.com","gandi.net"],"maxPagesPerSite":4}'
```

</details>

### [Company Profile from Domain: Name, Socials, Tech Stack](https://apify.com/arnaud437/company-profile-from-domain)

Turn domains into company profiles: name, legal name, country, city, logo, LinkedIn and social pages, tech stack, from each site. No personal data, no login.

Price: **$2.00 per 1,000 websites** (pay per result, error rows are free).

<details><summary>Input example and API call</summary>

```json
{
  "websites": ["apify.com", "stripe.com", "doctolib.fr"]
}
```

```bash
curl -X POST "https://api.apify.com/v2/acts/arnaud437~company-profile-from-domain/run-sync-get-dataset-items?token=$APIFY_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"websites":["apify.com","stripe.com","doctolib.fr"]}'
```

</details>

### [Tech Stack Detector: CMS, Analytics, Pixels & Hosting](https://apify.com/arnaud437/tech-stack-detector)

See what any website runs on: CMS, shop platform, analytics, ad pixels, live chat, cookie banner, payments and hosting. 150+ technologies, $2 per 1,000 sites.

Price: **$2 per 1,000 sites** (pay per result, error rows are free).

<details><summary>Input example and API call</summary>

```json
{
  "websites": ["https://apify.com", "allbirds.com", "wordpress.org"]
}
```

```bash
curl -X POST "https://api.apify.com/v2/acts/arnaud437~tech-stack-detector/run-sync-get-dataset-items?token=$APIFY_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"websites":["https://apify.com","allbirds.com","wordpress.org"]}'
```

</details>

### [Website Logo Finder: Logos, Favicons & Brand Colors](https://apify.com/arnaud437/website-logo-finder)

Logo, favicon, app icons, social image, brand name and colors of any website, from what the site publishes for browsers and search engines, for 1,000s of sites.

Price: **$1.00 per 1,000 websites** (pay per result, error rows are free).

<details><summary>Input example and API call</summary>

```json
{
  "websites": ["stripe.com", "apify.com", "notion.so"]
}
```

```bash
curl -X POST "https://api.apify.com/v2/acts/arnaud437~website-logo-finder/run-sync-get-dataset-items?token=$APIFY_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"websites":["stripe.com","apify.com","notion.so"]}'
```

</details>

### [Email Validator: MX, Disposable, Role & Typo Check (No SMTP)](https://apify.com/arnaud437/email-validator)

Check email lists without sending mail: syntax, mail servers (MX), disposable, role and free addresses, typos like gmial.com, mail provider. Fast and cheap.

Price: **$0.30 per 1,000 addresses checked** (pay per result, error rows are free).

<details><summary>Input example and API call</summary>

```json
{
  "emails": ["support@apify.com", "hello@mailinator.com", "contact@gmial.com"]
}
```

```bash
curl -X POST "https://api.apify.com/v2/acts/arnaud437~email-validator/run-sync-get-dataset-items?token=$APIFY_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"emails":["support@apify.com","hello@mailinator.com","contact@gmial.com"]}'
```

</details>

### [Email DNS Checker: SPF, DKIM, DMARC, BIMI & MTA-STS](https://apify.com/arnaud437/email-dns-checker)

Check how well a domain protects its email: SPF, DKIM, DMARC, BIMI, MTA-STS, the services that send its mail, and a grade from A to F. Up to 10,000 domains.

Price: **$1.50 per 1,000 domains** (pay per result, error rows are free).

<details><summary>Input example and API call</summary>

```json
{
  "domains": ["apify.com", "contact@doctolib.fr", "https://www.lemonde.fr/"],
  "dkimSelectors": ["mycompany"]
}
```

```bash
curl -X POST "https://api.apify.com/v2/acts/arnaud437~email-dns-checker/run-sync-get-dataset-items?token=$APIFY_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"domains":["apify.com","contact@doctolib.fr","https://www.lemonde.fr/"],"dkimSelectors":["mycompany"]}'
```

</details>

### [French Company Search: Official SIREN Data, No Personal Data](https://apify.com/arnaud437/french-company-search)

Search French companies in the official Sirene register by activity, area, size, revenue or label (RGE, Qualiopi), or check a SIREN list. No personal data.

<details><summary>Input example and API call</summary>

```json
{
  "mode": "search",
  "nafCodes": ["43.21A"],
  "departments": ["33"],
  "labels": ["rge"],
  "employeeRanges": ["11", "12"],
  "maxResults": 200
}
```

```bash
curl -X POST "https://api.apify.com/v2/acts/arnaud437~french-company-search/run-sync-get-dataset-items?token=$APIFY_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"mode":"search","nafCodes":["43.21A"],"departments":["33"],"labels":["rge"],"employeeRanges":["11","12"],"maxResults":200}'
```

</details>

### [EU Transparency Register: Lobbying Organisations & Changes](https://apify.com/arnaud437/eu-transparency-register)

Search the 17,000+ organisations of the official EU Transparency Register by country, policy area or lobbying costs, and track new, changed or removed entries.

<details><summary>Input example and API call</summary>

```json
{
  "countries": ["FR", "BE"],
  "interests": ["Energy", "Climate action"],
  "minDeclaredCosts": 100000,
  "mode": "changes",
  "stateKey": "energy-watch",
  "maxResults": 500
}
```

```bash
curl -X POST "https://api.apify.com/v2/acts/arnaud437~eu-transparency-register/run-sync-get-dataset-items?token=$APIFY_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"countries":["FR","BE"],"interests":["Energy","Climate action"],"minDeclaredCosts":100000,"mode":"changes","stateKey":"energy-watch","maxResults":500}'
```

</details>

### [SEC EDGAR Filings: 10-K, 10-Q, 8-K by Ticker or CIK](https://apify.com/arnaud437/sec-edgar-filings)

US company filings from the official SEC EDGAR: 10-K, 10-Q, 8-K and every other form by ticker or CIK, with dates, 8-K items and links to each document.

Price: **$1.00 per 1,000 filings** (pay per result, error rows are free).

<details><summary>Input example and API call</summary>

```json
{
  "companies": ["AAPL", "MSFT", "320193"],
  "formTypes": ["10-K", "8-K"],
  "lookbackDays": 365,
  "maxFilingsPerCompany": 20
}
```

```bash
curl -X POST "https://api.apify.com/v2/acts/arnaud437~sec-edgar-filings/run-sync-get-dataset-items?token=$APIFY_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"companies":["AAPL","MSFT","320193"],"formTypes":["10-K","8-K"],"lookbackDays":365,"maxFilingsPerCompany":20}'
```

</details>

### [Startup Funding Rounds: US Fundraising from SEC Form D](https://apify.com/arnaud437/startup-funding-sec)

New US startup and company fundraisings from official SEC Form D filings: amount raised, industry, state, investors, securities, daily, without personal data.

Price: **$2.00 per 1,000 fundraisings** (pay per result, error rows are free).

<details><summary>Input example and API call</summary>

```json
{
  "lookbackDays": 7,
  "excludeFunds": true,
  "industries": ["technology", "biotechnology"],
  "states": ["CA", "NY"],
  "minAmountSold": 1000000,
  "maxResults": 200
}
```

```bash
curl -X POST "https://api.apify.com/v2/acts/arnaud437~startup-funding-sec/run-sync-get-dataset-items?token=$APIFY_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"lookbackDays":7,"excludeFunds":true,"industries":["technology","biotechnology"],"states":["CA","NY"],"minAmountSold":1000000,"maxResults":200}'
```

</details>

### [Sanctions Screening: OFAC, EU and UN Lists (Companies)](https://apify.com/arnaud437/sanctions-screening)

Screen company and vessel names against the official OFAC, EU and UN sanctions lists: fuzzy matching, aliases, programs, countries and IMO numbers, in bulk.

Price: **$5.00 per 1,000 names** (pay per result, error rows are free).

<details><summary>Input example and API call</summary>

```json
{
  "names": ["Sovcomflot", "Rosneft Oil Company PJSC", "IMO 9187629", "Danone"],
  "lists": ["ofac-sdn", "ofac-consolidated", "eu", "un"],
  "minScore": 85,
  "maxMatches": 10
}
```

```bash
curl -X POST "https://api.apify.com/v2/acts/arnaud437~sanctions-screening/run-sync-get-dataset-items?token=$APIFY_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"names":["Sovcomflot","Rosneft Oil Company PJSC","IMO 9187629","Danone"],"lists":["ofac-sdn","ofac-consolidated","eu","un"],"minScore":85,"maxMatches":10}'
```

</details>

### [UK Public Tenders: Find a Tender and Contracts Finder](https://apify.com/arnaud437/uk-public-tenders)

UK public tenders and contract awards from the official Find a Tender and Contracts Finder: buyer, CPV, value, deadline, SME fit, winners and company numbers.

Price: **$1.00 per 1,000 notices** (pay per result, error rows are free).

<details><summary>Input example and API call</summary>

```json
{
  "stages": ["tender", "award"],
  "keywords": ["software", "cloud"],
  "cpvPrefixes": ["72", "48"],
  "onlySuitableForSme": true,
  "lookbackDays": 30
}
```

```bash
curl -X POST "https://api.apify.com/v2/acts/arnaud437~uk-public-tenders/run-sync-get-dataset-items?token=$APIFY_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"stages":["tender","award"],"keywords":["software","cloud"],"cpvPrefixes":["72","48"],"onlySuitableForSme":true,"lookbackDays":30}'
```

</details>


## Jobs and hiring

### [Company Jobs: Greenhouse, Lever, Ashby & Workday to JSON](https://apify.com/arnaud437/company-jobs)

Get open jobs from company careers pages on Greenhouse, Lever, Ashby and Workday: title, team, location, remote, salary, link. New-job alerts, no personal data.

<details><summary>Input example and API call</summary>

```json
{
  "companies": [
    "https://job-boards.greenhouse.io/airbnb",
    "https://jobs.lever.co/spotify",
    "ashby:ramp",
    "https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite"
  ],
  "keywords": ["engineer", "product"],
  "workplaceTypes": ["remote", "hybrid"],
  "postedWithinDays": 30,
  "maxResults": 500
}
```

```bash
curl -X POST "https://api.apify.com/v2/acts/arnaud437~company-jobs/run-sync-get-dataset-items?token=$APIFY_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"companies":["https://job-boards.greenhouse.io/airbnb","https://jobs.lever.co/spotify","ashby:ramp","https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite"],"keywords":["engineer","product"],"workplaceTypes":["remote","hybrid"],"postedWithinDays":30,"maxResults":500}'
```

</details>

### [Greenhouse Jobs Scraper: Open Jobs of Any Company](https://apify.com/arnaud437/greenhouse-jobs)

Open jobs of any company hiring with Greenhouse: title, department, office, remote, dates and full description, from its name or link, via the official API.

Price: **$1.00 per 1,000 jobs** (pay per result, error rows are free).

<details><summary>Input example and API call</summary>

```json
{
  "boards": ["gitlab", "https://job-boards.greenhouse.io/another-company"],
  "titleKeywords": ["engineer", "sales"],
  "includeDescription": true,
  "maxJobsPerBoard": 500
}
```

```bash
curl -X POST "https://api.apify.com/v2/acts/arnaud437~greenhouse-jobs/run-sync-get-dataset-items?token=$APIFY_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"boards":["gitlab","https://job-boards.greenhouse.io/another-company"],"titleKeywords":["engineer","sales"],"includeDescription":true,"maxJobsPerBoard":500}'
```

</details>

### [Lever Jobs Scraper: Open Jobs of Any Company](https://apify.com/arnaud437/lever-jobs)

Open jobs of any company hiring with Lever: title, team, place, remote, contract, salary and full description, from its name or link, via the official API.

Price: **$1.00 per 1,000 jobs** (pay per result, error rows are free).

<details><summary>Input example and API call</summary>

```json
{
  "boards": ["leverdemo", "https://jobs.eu.lever.co/another-company"],
  "titleKeywords": ["engineer", "sales"],
  "includeDescription": true,
  "maxJobsPerBoard": 500
}
```

```bash
curl -X POST "https://api.apify.com/v2/acts/arnaud437~lever-jobs/run-sync-get-dataset-items?token=$APIFY_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"boards":["leverdemo","https://jobs.eu.lever.co/another-company"],"titleKeywords":["engineer","sales"],"includeDescription":true,"maxJobsPerBoard":500}'
```

</details>

### [Ashby Jobs Scraper: Open Jobs of Any Company](https://apify.com/arnaud437/ashby-jobs)

Open jobs of any company hiring with Ashby, the platform of AI start-ups: title, team, place, remote, contract, pay and description, via the official API.

Price: **$1.00 per 1,000 jobs** (pay per result, error rows are free).

<details><summary>Input example and API call</summary>

```json
{
  "boards": ["ashby", "https://jobs.ashbyhq.com/another-company"],
  "titleKeywords": ["engineer", "sales"],
  "includeDescription": true,
  "maxJobsPerBoard": 500
}
```

```bash
curl -X POST "https://api.apify.com/v2/acts/arnaud437~ashby-jobs/run-sync-get-dataset-items?token=$APIFY_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"boards":["ashby","https://jobs.ashbyhq.com/another-company"],"titleKeywords":["engineer","sales"],"includeDescription":true,"maxJobsPerBoard":500}'
```

</details>

### [Workable Jobs Scraper: Open Jobs of Any Company](https://apify.com/arnaud437/workable-jobs)

Open jobs of any company hiring with Workable: title, department, city, country, remote, contract type, date and full description, from its name or link.

Price: **$1.00 per 1,000 jobs** (pay per result, error rows are free).

<details><summary>Input example and API call</summary>

```json
{
  "boards": ["huggingface", "https://apply.workable.com/another-company"],
  "titleKeywords": ["engineer", "sales"],
  "includeDescription": true,
  "maxJobsPerBoard": 500
}
```

```bash
curl -X POST "https://api.apify.com/v2/acts/arnaud437~workable-jobs/run-sync-get-dataset-items?token=$APIFY_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"boards":["huggingface","https://apply.workable.com/another-company"],"titleKeywords":["engineer","sales"],"includeDescription":true,"maxJobsPerBoard":500}'
```

</details>

### [Personio Jobs Scraper: Open Jobs of Any Company](https://apify.com/arnaud437/personio-jobs)

Open jobs of any company hiring with Personio: title, department, office, contract type, schedule, publication date and full description, from its name or link.

Price: **$1.00 per 1,000 jobs** (pay per result, error rows are free).

<details><summary>Input example and API call</summary>

```json
{
  "boards": ["personio", "https://another-company.jobs.personio.de"],
  "titleKeywords": ["engineer", "sales"],
  "includeDescription": true,
  "maxJobsPerBoard": 500
}
```

```bash
curl -X POST "https://api.apify.com/v2/acts/arnaud437~personio-jobs/run-sync-get-dataset-items?token=$APIFY_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"boards":["personio","https://another-company.jobs.personio.de"],"titleKeywords":["engineer","sales"],"includeDescription":true,"maxJobsPerBoard":500}'
```

</details>

### [Recruitee Jobs Scraper: Open Jobs of Any Company](https://apify.com/arnaud437/recruitee-jobs)

Open jobs of any company hiring with Recruitee: title, department, city, country, remote or hybrid, contract, salary, dates and description, by name or link.

Price: **$1.00 per 1,000 jobs** (pay per result, error rows are free).

<details><summary>Input example and API call</summary>

```json
{
  "boards": ["bunq", "https://another-company.recruitee.com"],
  "titleKeywords": ["engineer", "sales"],
  "includeDescription": true,
  "maxJobsPerBoard": 500
}
```

```bash
curl -X POST "https://api.apify.com/v2/acts/arnaud437~recruitee-jobs/run-sync-get-dataset-items?token=$APIFY_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"boards":["bunq","https://another-company.recruitee.com"],"titleKeywords":["engineer","sales"],"includeDescription":true,"maxJobsPerBoard":500}'
```

</details>

### [Breezy HR Jobs Scraper: Open Jobs of Any Company](https://apify.com/arnaud437/breezy-jobs)

Open jobs of any company hiring with Breezy HR: title, department, city, state, country, remote, contract type, salary, date and description, by name or link.

Price: **$1.00 per 1,000 jobs** (pay per result, error rows are free).

<details><summary>Input example and API call</summary>

```json
{
  "boards": ["embraer", "https://another-company.breezy.hr"],
  "titleKeywords": ["engineer", "sales"],
  "includeDescription": true,
  "maxJobsPerBoard": 500
}
```

```bash
curl -X POST "https://api.apify.com/v2/acts/arnaud437~breezy-jobs/run-sync-get-dataset-items?token=$APIFY_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"boards":["embraer","https://another-company.breezy.hr"],"titleKeywords":["engineer","sales"],"includeDescription":true,"maxJobsPerBoard":500}'
```

</details>

### [Job Posting Extractor: Job Ads of Any Web Page](https://apify.com/arnaud437/job-posting-extractor)

Job ads of any web page that marks them up for Google (schema.org JobPosting): title, company, city, country, contract, salary, date and full description.

Price: **$1.00 per 1,000 jobs** (pay per result, error rows are free).

<details><summary>Input example and API call</summary>

```json
{
  "urls": [
    "https://tado.jobs.personio.de/job/2502124",
    "https://embraer.breezy.hr/p/4658211f5c93-a-p-technician"
  ],
  "includeDescription": true
}
```

```bash
curl -X POST "https://api.apify.com/v2/acts/arnaud437~job-posting-extractor/run-sync-get-dataset-items?token=$APIFY_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"urls":["https://tado.jobs.personio.de/job/2502124","https://embraer.breezy.hr/p/4658211f5c93-a-p-technician"],"includeDescription":true}'
```

</details>

### [ATS Detector: Recruiting Software of Any Company](https://apify.com/arnaud437/ats-detector)

Which recruiting software (ATS) a company uses: Workable, Greenhouse, Lever, Personio, Ashby…, read from its website, with its careers page and job board link.

Price: **$2.00 per 1,000 websites** (pay per result, error rows are free).

<details><summary>Input example and API call</summary>

```json
{
  "websites": ["huggingface.co", "qonto.com", "tado.com"]
}
```

```bash
curl -X POST "https://api.apify.com/v2/acts/arnaud437~ats-detector/run-sync-get-dataset-items?token=$APIFY_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"websites":["huggingface.co","qonto.com","tado.com"]}'
```

</details>

### [Hiring Signal Watch: Job Openings of Companies Over Time](https://apify.com/arnaud437/hiring-signal-watch)

Follow the open jobs of companies over time: count, new and closed jobs, growing or shrinking teams, top departments and countries, from careers links.

Price: **$2.00 per 1,000 company checks** (pay per result, error rows are free).

<details><summary>Input example and API call</summary>

```json
{
  "companies": ["https://apply.workable.com/huggingface/", "bunq.recruitee.com"],
  "onlyChanges": false,
  "stateKey": "prospects"
}
```

```bash
curl -X POST "https://api.apify.com/v2/acts/arnaud437~hiring-signal-watch/run-sync-get-dataset-items?token=$APIFY_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"companies":["https://apply.workable.com/huggingface/","bunq.recruitee.com"],"onlyChanges":false,"stateKey":"prospects"}'
```

</details>


## Websites, SEO and AI

### [Website to Markdown: Fast Crawler for LLM & RAG (No Browser)](https://apify.com/arnaud437/website-to-markdown)

Turn web pages into clean Markdown for LLMs, RAG and AI agents: main content only, menus and footers removed, can follow site links. $1 per 1,000 pages.

Price: **$1 per 1,000 pages** (pay per result, error rows are free).

<details><summary>Input example and API call</summary>

```json
{
  "urls": ["https://docs.apify.com/platform/actors"],
  "maxPagesPerUrl": 5,
  "onlyMainContent": true,
  "includeLinks": true,
  "includeImages": false
}
```

```bash
curl -X POST "https://api.apify.com/v2/acts/arnaud437~website-to-markdown/run-sync-get-dataset-items?token=$APIFY_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"urls":["https://docs.apify.com/platform/actors"],"maxPagesPerUrl":5,"onlyMainContent":true,"includeLinks":true,"includeImages":false}'
```

</details>

### [llms.txt Generator: AI-Ready Site Map for Any Website](https://apify.com/arnaud437/llms-txt-generator)

Generate a llms.txt file for any website, without AI: site name, summary and main pages grouped by section, with titles and descriptions, from the sitemap.

Price: **$20.00 per 1,000 sites** (pay per result, error rows are free).

<details><summary>Input example and API call</summary>

```json
{
  "sites": ["apify.com", "https://stripe.com/fr/"],
  "maxPages": 20
}
```

```bash
curl -X POST "https://api.apify.com/v2/acts/arnaud437~llms-txt-generator/run-sync-get-dataset-items?token=$APIFY_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"sites":["apify.com","https://stripe.com/fr/"],"maxPages":20}'
```

</details>

### [AI Readiness Checker: GPTBot, ClaudeBot, llms.txt & AI SEO](https://apify.com/arnaud437/ai-readiness-checker)

Check if AI search can read and cite a website: robots.txt rules for 17 AI bots (GPTBot, ClaudeBot, PerplexityBot...), llms.txt, schema.org, a score and fixes.

Price: **$2.00 per 1,000 websites** (pay per result, error rows are free).

<details><summary>Input example and API call</summary>

```json
{
  "websites": ["apify.com", "nytimes.com", "stripe.com"]
}
```

```bash
curl -X POST "https://api.apify.com/v2/acts/arnaud437~ai-readiness-checker/run-sync-get-dataset-items?token=$APIFY_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"websites":["apify.com","nytimes.com","stripe.com"]}'
```

</details>

### [SEO Page Audit: Title, Meta, H1, Canonical, Schema & Score](https://apify.com/arnaud437/seo-page-audit)

Audit the on-page SEO of any URL list: title, meta description, H1, canonical, noindex, alt texts, Open Graph, schema.org, speed, a score and plain issues.

Price: **$2.00 per 1,000 pages** (pay per result, error rows are free).

<details><summary>Input example and API call</summary>

```json
{
  "urls": ["apify.com", "https://docs.apify.com/platform", "https://www.wikipedia.org/"]
}
```

```bash
curl -X POST "https://api.apify.com/v2/acts/arnaud437~seo-page-audit/run-sync-get-dataset-items?token=$APIFY_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"urls":["apify.com","https://docs.apify.com/platform","https://www.wikipedia.org/"]}'
```

</details>

### [Structured Data Extractor: Schema.org, JSON-LD & Open Graph](https://apify.com/arnaud437/structured-data-extractor)

Schema.org JSON-LD, microdata, Open Graph and Twitter Card tags of any web page, with the fields Google rich results miss, as clean JSON, without personal data.

Price: **$1.00 per 1,000 pages** (pay per result, error rows are free).

<details><summary>Input example and API call</summary>

```json
{
  "urls": ["https://apify.com/", "https://www.bbc.com/news"],
  "includeJsonLd": true,
  "types": []
}
```

```bash
curl -X POST "https://api.apify.com/v2/acts/arnaud437~structured-data-extractor/run-sync-get-dataset-items?token=$APIFY_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"urls":["https://apify.com/","https://www.bbc.com/news"],"includeJsonLd":true,"types":[]}'
```

</details>

### [Sitemap Extractor: All URLs of a Site, Lastmod & Priority](https://apify.com/arnaud437/sitemap-extractor)

Every URL a site lists in its sitemaps: robots.txt and sitemap indexes followed, with last modified date, change frequency, priority and images. 1,000 sites.

Price: **$0.50 per 1,000 URLs** (pay per result, error rows are free).

<details><summary>Input example and API call</summary>

```json
{
  "sites": ["apify.com", "https://blog.apify.com/sitemap.xml"],
  "maxUrlsPerSite": 100
}
```

```bash
curl -X POST "https://api.apify.com/v2/acts/arnaud437~sitemap-extractor/run-sync-get-dataset-items?token=$APIFY_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"sites":["apify.com","https://blog.apify.com/sitemap.xml"],"maxUrlsPerSite":100}'
```

</details>

### [Broken Link Checker: Crawl a Site, 404s, Dead Links & Images](https://apify.com/arnaud437/broken-link-checker)

Crawl a website and check every link and image: 404s, dead domains and errors listed per page, with link text, status code and error. External links too.

Price: **$3.00 per 1,000 pages** (pay per result, error rows are free).

<details><summary>Input example and API call</summary>

```json
{
  "urls": ["https://en.wikipedia.org/wiki/Web_scraping"],
  "maxPagesPerSite": 1,
  "checkExternal": true,
  "checkImages": true
}
```

```bash
curl -X POST "https://api.apify.com/v2/acts/arnaud437~broken-link-checker/run-sync-get-dataset-items?token=$APIFY_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"urls":["https://en.wikipedia.org/wiki/Web_scraping"],"maxPagesPerSite":1,"checkExternal":true,"checkImages":true}'
```

</details>

### [Redirect Checker: Full Chain, Status Codes, Loops & Timing](https://apify.com/arnaud437/redirect-checker)

Follow every redirect of a list of URLs: each hop with its status code and time, final URL, loops, HTTP to HTTPS, meta refresh and SEO issues. Up to 10,000.

Price: **$1.00 per 1,000 URLs** (pay per result, error rows are free).

<details><summary>Input example and API call</summary>

```json
{
  "urls": ["apify.com", "http://www.apify.com/store", "https://github.com/apify"]
}
```

```bash
curl -X POST "https://api.apify.com/v2/acts/arnaud437~redirect-checker/run-sync-get-dataset-items?token=$APIFY_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"urls":["apify.com","http://www.apify.com/store","https://github.com/apify"]}'
```

</details>

### [SSL Certificate Checker: Expiry, Issuer, Chain, HSTS & Grade](https://apify.com/arnaud437/ssl-certificate-checker)

Check the SSL/TLS certificate of any website: days to expiry, issuer, chain, domains covered, key, TLS version, HTTPS redirect, HSTS and a grade from A to F.

Price: **$2.00 per 1,000 hosts** (pay per result, error rows are free).

<details><summary>Input example and API call</summary>

```json
{
  "domains": ["apify.com", "https://www.lemonde.fr/", "expired.badssl.com", "mail.example.com:993"]
}
```

```bash
curl -X POST "https://api.apify.com/v2/acts/arnaud437~ssl-certificate-checker/run-sync-get-dataset-items?token=$APIFY_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"domains":["apify.com","https://www.lemonde.fr/","expired.badssl.com","mail.example.com:993"]}'
```

</details>

### [Website Uptime Checker: Status, Response Time, Keyword](https://apify.com/arnaud437/website-uptime-checker)

Check if thousands of websites are up: HTTP status, response time, redirects, page title and a keyword test, with the reason when a site is down (DNS, timeout).

Price: **$0.50 per 1,000 links** (pay per result, error rows are free).

<details><summary>Input example and API call</summary>

```json
{
  "urls": ["apify.com", "www.service-public.fr", "this-domain-does-not-exist-4821.com"],
  "keyword": "",
  "slowAfterMs": 3000
}
```

```bash
curl -X POST "https://api.apify.com/v2/acts/arnaud437~website-uptime-checker/run-sync-get-dataset-items?token=$APIFY_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"urls":["apify.com","www.service-public.fr","this-domain-does-not-exist-4821.com"],"keyword":"","slowAfterMs":3000}'
```

</details>

### [Domain Checker: Availability, Expiry, Registrar & Age (RDAP)](https://apify.com/arnaud437/domain-checker)

Check if domains are free or taken, with registrar, creation and expiry dates, age, status, name servers and DNSSEC, from official RDAP. Up to 10,000 per run.

Price: **$1.00 per 1,000 domains** (pay per result, error rows are free).

<details><summary>Input example and API call</summary>

```json
{
  "domains": ["apify.com", "https://www.lemonde.fr/", "contact@openai.ai", "my-new-brand-2027.com"]
}
```

```bash
curl -X POST "https://api.apify.com/v2/acts/arnaud437~domain-checker/run-sync-get-dataset-items?token=$APIFY_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"domains":["apify.com","https://www.lemonde.fr/","contact@openai.ai","my-new-brand-2027.com"]}'
```

</details>

### [AI Model Prices: Compare 400+ LLM Prices and Features](https://apify.com/arnaud437/ai-model-prices)

Price per million tokens, context window, modalities and features (tools, reasoning, JSON) of 400+ AI models from OpenAI, Anthropic, Google, Meta and others.

Price: **$0.50 per 1,000 models** (pay per result, error rows are free).

<details><summary>Input example and API call</summary>

```json
{
  "providers": ["openai", "anthropic", "google"],
  "requiredFeatures": ["tools"],
  "minContextLength": 128000,
  "sortBy": "promptPrice",
  "maxResults": 50
}
```

```bash
curl -X POST "https://api.apify.com/v2/acts/arnaud437~ai-model-prices/run-sync-get-dataset-items?token=$APIFY_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"providers":["openai","anthropic","google"],"requiredFeatures":["tools"],"minContextLength":128000,"sortBy":"promptPrice","maxResults":50}'
```

</details>

### [npm and PyPI Package Stats: Downloads, Versions](https://apify.com/arnaud437/package-registry-stats)

npm and PyPI package stats in bulk: latest version, licence, repository, release dates, dependencies and npm weekly and monthly downloads, from the registries.

Price: **$1.00 per 1,000 packages** (pay per result, error rows are free).

<details><summary>Input example and API call</summary>

```json
{
  "npmPackages": ["react", "@types/node", "request"],
  "pypiPackages": ["requests", "django"]
}
```

```bash
curl -X POST "https://api.apify.com/v2/acts/arnaud437~package-registry-stats/run-sync-get-dataset-items?token=$APIFY_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"npmPackages":["react","@types/node","request"],"pypiPackages":["requests","django"]}'
```

</details>

### [Wikipedia Pageviews: Article Views and Top Articles](https://apify.com/arnaud437/wikipedia-pageviews)

Wikipedia pageviews in bulk: daily or monthly views of any article, or the most viewed articles of a day or a month, from the official Wikimedia Pageviews API.

Price: **$0.50 per 1,000 articles** (pay per result, error rows are free).

<details><summary>Input example and API call</summary>

```json
{
  "mode": "articles",
  "project": "en.wikipedia",
  "articles": ["Eiffel Tower", "https://en.wikipedia.org/wiki/Bitcoin"],
  "granularity": "daily",
  "lookbackDays": 3
}
```

```bash
curl -X POST "https://api.apify.com/v2/acts/arnaud437~wikipedia-pageviews/run-sync-get-dataset-items?token=$APIFY_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"mode":"articles","project":"en.wikipedia","articles":["Eiffel Tower","https://en.wikipedia.org/wiki/Bitcoin"],"granularity":"daily","lookbackDays":3}'
```

</details>


## Open data and lookups

### [Clinical Trials Search: ClinicalTrials.gov Studies](https://apify.com/arnaud437/clinical-trials)

Search ClinicalTrials.gov: studies by condition, drug, sponsor, phase, status and country, with sites, dates and enrollment. No contacts or investigator names.

Price: **$1.00 per 1,000 trials** (pay per result, error rows are free).

<details><summary>Input example and API call</summary>

```json
{
  "conditions": ["breast cancer"],
  "interventions": ["trastuzumab deruxtecan"],
  "locations": ["France"],
  "statuses": ["RECRUITING", "NOT_YET_RECRUITING"],
  "phases": ["PHASE3"],
  "maxResults": 200
}
```

```bash
curl -X POST "https://api.apify.com/v2/acts/arnaud437~clinical-trials/run-sync-get-dataset-items?token=$APIFY_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"conditions":["breast cancer"],"interventions":["trastuzumab deruxtecan"],"locations":["France"],"statuses":["RECRUITING","NOT_YET_RECRUITING"],"phases":["PHASE3"],"maxResults":200}'
```

</details>

### [FDA Recalls: Food, Drug and Medical Device Recalls](https://apify.com/arnaud437/fda-recalls)

Food, drug and medical device recalls from the official openFDA enforcement reports: class, reason, product, lot codes, firm and dates. Filter by keyword.

Price: **$1.00 per 1,000 recalls** (pay per result, error rows are free).

<details><summary>Input example and API call</summary>

```json
{
  "productTypes": ["food"],
  "keywords": ["salmonella", "listeria"],
  "classifications": ["Class I"],
  "lookbackDays": 90,
  "maxResults": 500
}
```

```bash
curl -X POST "https://api.apify.com/v2/acts/arnaud437~fda-recalls/run-sync-get-dataset-items?token=$APIFY_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"productTypes":["food"],"keywords":["salmonella","listeria"],"classifications":["Class I"],"lookbackDays":90,"maxResults":500}'
```

</details>

### [France Electricity Mix: RTE éCO2mix Data](https://apify.com/arnaud437/france-electricity-mix)

France's electricity mix every 15 minutes from RTE éCO2mix: consumption, nuclear, wind, solar, hydro, gas, CO2 per kWh and exchanges, national or by region.

Price: **$0.25 per 1,000 rows** (pay per result, error rows are free).

<details><summary>Input example and API call</summary>

```json
{
  "scope": "regional",
  "regions": ["Bretagne", "Île-de-France"],
  "since": "2026-01-01",
  "until": "2026-01-31",
  "interval": "hour",
  "maxResults": 5000
}
```

```bash
curl -X POST "https://api.apify.com/v2/acts/arnaud437~france-electricity-mix/run-sync-get-dataset-items?token=$APIFY_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"scope":"regional","regions":["Bretagne","Île-de-France"],"since":"2026-01-01","until":"2026-01-31","interval":"hour","maxResults":5000}'
```

</details>

### [France Fuel Prices: Every Station, Live Feed](https://apify.com/arnaud437/france-fuel-prices)

Fuel prices of every petrol station in France from the official government feed: diesel, SP95, SP98, E10, E85, LPG, with address, hours and shortages.

Price: **$0.50 per 1,000 stations** (pay per result, error rows are free).

<details><summary>Input example and API call</summary>

```json
{
  "cities": ["Lyon"],
  "fuels": ["e85"],
  "cheapestFirst": "e85",
  "maxResults": 10
}
```

```bash
curl -X POST "https://api.apify.com/v2/acts/arnaud437~france-fuel-prices/run-sync-get-dataset-items?token=$APIFY_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"cities":["Lyon"],"fuels":["e85"],"cheapestFirst":"e85","maxResults":10}'
```

</details>

### [IBAN Validator: Bulk Check, Bank Code and SEPA](https://apify.com/arnaud437/iban-validator)

Bulk-check IBANs offline: valid or not and why, country, bank and branch codes, SEPA zone and national key. No IBAN is sent anywhere or written back in full.

Price: **$0.50 per 1,000 IBANs** (pay per result, error rows are free).

<details><summary>Input example and API call</summary>

```json
{
  "ibans": [
    "FR14 2004 1010 0505 0001 3M02 606",
    "DE89 3704 0044 0532 0130 00",
    "GB29 NWBK 6016 1331 9268 19"
  ]
}
```

```bash
curl -X POST "https://api.apify.com/v2/acts/arnaud437~iban-validator/run-sync-get-dataset-items?token=$APIFY_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"ibans":["FR14 2004 1010 0505 0001 3M02 606","DE89 3704 0044 0532 0130 00","GB29 NWBK 6016 1331 9268 19"]}'
```

</details>

### [Open Food Facts Barcode Lookup: Nutri-Score, Nutrition](https://apify.com/arnaud437/open-food-facts-ean)

Look up food products by EAN barcode in Open Food Facts: name, brand, ingredients, allergens, Nutri-Score, NOVA, Eco-Score and nutrition per 100 g, in bulk.

Price: **$1.00 per 1,000 products found** (pay per result, error rows are free).

<details><summary>Input example and API call</summary>

```json
{
  "barcodes": ["3017624010701", "5449000000996", "3274080005003"],
  "language": "en"
}
```

```bash
curl -X POST "https://api.apify.com/v2/acts/arnaud437~open-food-facts-ean/run-sync-get-dataset-items?token=$APIFY_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"barcodes":["3017624010701","5449000000996","3274080005003"],"language":"en"}'
```

</details>

### [France & EU Food and Product Recall Watch by EAN](https://apify.com/arnaud437/recall-watch-ean)

Checks EAN barcodes or keywords against official food and product recalls in France (RappelConso) and the EU (Safety Gate). Only-new mode for daily watches.

<details><summary>Input example and API call</summary>

```json
{}
```

```bash
curl -X POST "https://api.apify.com/v2/acts/arnaud437~recall-watch-ean/run-sync-get-dataset-items?token=$APIFY_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{}'
```

</details>

### [VIN Decoder: Vehicle Specs and Safety Recalls by VIN](https://apify.com/arnaud437/vin-decoder)

Decode VINs in bulk with the official NHTSA vPIC database: make, model, year, trim, body, engine, fuel and plant, plus each vehicle's NHTSA safety recalls.

Price: **$2.00 per 1,000 VINs** (pay per result, error rows are free).

<details><summary>Input example and API call</summary>

```json
{
  "vins": ["1HGCM82633A004352", "5YJ3E1EA2KF317000"],
  "includeRecalls": true
}
```

```bash
curl -X POST "https://api.apify.com/v2/acts/arnaud437~vin-decoder/run-sync-get-dataset-items?token=$APIFY_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"vins":["1HGCM82633A004352","5YJ3E1EA2KF317000"],"includeRecalls":true}'
```

</details>

## Questions and ideas

Open an issue on the Actor's page on Apify (« Issues » tab): every message is read. Missing a source you need? Open an issue here.
