# Awesome URL APIs

A curated list of URL-based APIs for website previews, screenshots, metadata, favicons, redirects, DNS, WHOIS, headers, tech stacks, social media, security, and performance.

## Table of Contents

- [Website Preview & Screenshots](#website-preview--screenshots)
- [Favicon & Logo APIs](#favicon--logo-apis)
- [Metadata & Redirects](#metadata--redirects)
- [DNS & WHOIS](#dns--whois)
- [Headers & Tech Stack](#headers--tech-stack)
- [Social Media & Content](#social-media--content)
- [Security & Validation](#security--validation)
- [Performance & Analytics](#performance--analytics)
- [Contributing](#contributing)
- [License](#license)

## Website Preview & Screenshots

APIs for generating website screenshots and previews.

### Microlink
**Description:** Fetches screenshots and metadata with customizable viewport, delay, and quality settings.  
**API Endpoint:** `https://api.microlink.io`  
**Requires Key:** No  
**Parameters:**
- `url` (string, required) - Target URL
- `screenshot` (boolean) - Enable screenshot capture
- `meta` (boolean) - Include metadata
- `screenshot.type` (png/jpeg) - Image format
- `screenshot.delay` (number, ms) - Delay before capture
- `screenshot.fullPage` (boolean) - Full page capture
- `screenshot.quality` (number, 0-100) - Image quality
- `screenshot.viewport.width` (number) - Viewport width
- `screenshot.viewport.height` (number) - Viewport height
- `ttl` (number, cache seconds) - Cache duration

### Thum.io
**Description:** Captures screenshots with adjustable width, crop, and JPEG quality.  
**API Endpoint:** `https://image.thum.io/get`  
**Requires Key:** No  
**Parameters:**
- `url` (string, required) - Target URL
- `width` (number, pixels) - Image width
- `crop` (number, height in pixels) - Crop height
- `fullscreen` (boolean) - Full screen capture
- `quality` (number, 0-100) - JPEG quality

### ScreenshotOne
**Description:** High-quality screenshot API with full-page capture and viewport options.  
**API Endpoint:** `https://api.screenshotone.com/take`  
**Requires Key:** Yes  
**Parameters:**
- `url` (string, required) - Target URL
- `access_key` (string, required) - API access key
- `full_page` (boolean) - Full page capture
- `width` (number, pixels) - Image width
- `height` (number, pixels) - Image height
- `format` (png/jpeg) - Image format
- `delay` (number, ms) - Delay before capture

### Page2Images
**Description:** Generates website screenshots with customizable device emulation.  
**API Endpoint:** `https://api.page2images.com/restfullink`  
**Requires Key:** Yes  
**Parameters:**
- `url` (string, required) - Target URL
- `key` (string, required) - API key
- `device` (number, 0-11) - Device type
- `width` (number) - Image width
- `fullpage` (boolean) - Full page capture
- `delay` (number, ms) - Delay before capture

### Urlbox
**Description:** Renders screenshots with advanced options like CSS injection and JavaScript execution.  
**API Endpoint:** `https://api.urlbox.io/v1/png`  
**Requires Key:** Yes  
**Parameters:**
- `url` (string, required) - Target URL
- `api_key` (string, required) - API key
- `width` (number) - Image width
- `height` (number) - Image height
- `full_page` (boolean) - Full page capture
- `format` (png/jpeg) - Image format
- `delay` (number, ms) - Delay before capture
- `user_agent` (string) - Custom user agent

### Browshot
**Description:** Captures screenshots across multiple browsers and devices.  
**API Endpoint:** `https://api.browshot.com/api/v1/screenshot/create`  
**Requires Key:** Yes  
**Parameters:**
- `url` (string, required) - Target URL
- `key` (string, required) - API key
- `browser` (string) - Browser type (e.g., chrome)
- `width` (number) - Image width
- `height` (number) - Image height
- `delay` (number, ms) - Delay before capture

### ScreenshotMachine
**Description:** Provides screenshots with options for mobile and desktop views.  
**API Endpoint:** `https://api.screenshotmachine.com`  
**Requires Key:** Yes  
**Parameters:**
- `url` (string, required) - Target URL
- `key` (string, required) - API key
- `dimension` (string) - Image dimensions (e.g., 1024x768)
- `device` (desktop/mobile) - Device type
- `format` (png/jpeg) - Image format
- `delay` (number, ms) - Delay before capture

### Webshot API
**Description:** Simple API for website screenshots with format options (PNG, JPEG).  
**API Endpoint:** `https://api.webshotapi.com`  
**Requires Key:** Yes  
**Parameters:**
- `url` (string, required) - Target URL
- `key` (string, required) - API key
- `width` (number) - Image width
- `height` (number) - Image height
- `format` (png/jpeg) - Image format
- `full_page` (boolean) - Full page capture

### Apiflash
**Description:** Fast screenshot API with cloud-based rendering.  
**API Endpoint:** `https://api.apiflash.com/v1/urltoimage`  
**Requires Key:** Yes  
**Parameters:**
- `url` (string, required) - Target URL
- `access_key` (string, required) - API access key
- `width` (number) - Image width
- `height` (number) - Image height
- `full_page` (boolean) - Full page capture
- `format` (png/jpeg) - Image format
- `delay` (number, ms) - Delay before capture

### Capture by Techulus
**Description:** Captures full-page screenshots with customizable delays.  
**API Endpoint:** `https://capture.techulus.com/api/v1/screenshot`  
**Requires Key:** Yes  
**Parameters:**
- `url` (string, required) - Target URL
- `api_key` (string, required) - API key
- `width` (number) - Image width
- `height` (number) - Image height
- `full_page` (boolean) - Full page capture
- `delay` (number, ms) - Delay before capture

## Favicon & Logo APIs

APIs for retrieving website favicons and logos.

### Google Favicon
**Description:** Retrieves favicons with customizable sizes.  
**API Endpoint:** `https://www.google.com/s2/favicons`  
**Requires Key:** No  
**Parameters:**
- `domain` (string, required) - Target domain
- `sz` (number) - Icon size (16/32/64/128)

### DuckDuckGo Favicon
**Description:** Simple favicon retrieval by domain.  
**API Endpoint:** `https://icons.duckduckgo.com/ip3/{domain}.ico`  
**Requires Key:** No  
**Parameters:**
- `ip3` (string, required) - Target domain

### Clearbit Logo
**Description:** Fetches logos for websites based on domain.  
**API Endpoint:** `https://logo.clearbit.com/{domain}`  
**Requires Key:** No  
**Parameters:**
- `domain` (string, required) - Target domain
- `size` (number, optional) - Logo size

### FaviconKit
**Description:** Retrieves favicons in various sizes, including high-resolution.  
**API Endpoint:** `https://faviconkit.com/favicons/{domain}`  
**Requires Key:** No  
**Parameters:**
- `domain` (string, required) - Target domain
- `size` (number) - Icon size (e.g., 128)

### Icon Horse
**Description:** Provides high-quality favicons with fallback options.  
**API Endpoint:** `https://icon.horse/icon/{domain}`  
**Requires Key:** No  
**Parameters:**
- `url` (string, required) - Target URL
- `size` (number, optional) - Icon size

### Favicon Grabber
**Description:** Fetches favicons with support for multiple formats.  
**API Endpoint:** `https://favicongrabber.com/api/grab/{domain}`  
**Requires Key:** No  
**Parameters:**
- `domain` (string, required) - Target domain

### BestIcon
**Description:** Retrieves favicons with size and format customization.  
**API Endpoint:** `https://besticon-demo.herokuapp.com/allicons.json`  
**Requires Key:** No  
**Parameters:**
- `url` (string, required) - Target URL
- `size` (number) - Icon size (e.g., 80)
- `formats` (string) - Icon formats (e.g., ico,png)

## Metadata & Redirects

APIs for extracting metadata and tracking URL redirects.

### Microlink Redirects
**Description:** Tracks redirect chains and returns status codes and metadata.  
**API Endpoint:** `https://api.microlink.io`  
**Requires Key:** No  
**Parameters:**
- `url` (string, required) - Target URL
- `meta` (boolean) - Include metadata
- `redirects` (boolean) - Track redirects
- `ttl` (number) - Cache duration (seconds)

### Microlink HTML Source
**Description:** Retrieves raw HTML source of a webpage.  
**API Endpoint:** `https://api.microlink.io`  
**Requires Key:** No  
**Parameters:**
- `url` (string, required) - Target URL
- `embed` (string) - Embed type (e.g., html)
- `ttl` (number) - Cache duration (seconds)

### ApyHub Link Preview
**Description:** Fetches Open Graph metadata and checks for malicious URLs.  
**API Endpoint:** `https://api.apyhub.com/utility/extract/link-preview`  
**Requires Key:** Yes  
**Parameters:**
- `url` (string, required) - Target URL
- `api_key` (string, required) - API key
- `output` (string) - Output format (e.g., json)

### LinkPreview.io
**Description:** Extracts metadata like title, description, and images.  
**API Endpoint:** `https://api.linkpreview.net`  
**Requires Key:** Yes  
**Parameters:**
- `url` (string, required) - Target URL
- `key` (string, required) - API key
- `fields` (string) - Fields to extract (e.g., title,description)

### OpenGraph.io
**Description:** Retrieves Open Graph and other metadata from URLs.  
**API Endpoint:** `https://opengraph.io/api/1.1/site`  
**Requires Key:** Yes  
**Parameters:**
- `url` (string, required) - Target URL
- `app_id` (string, required) - App ID
- `accept_lang` (string, optional) - Language preference

### URL Meta
**Description:** Scrapes metadata including title, description, and images.  
**API Endpoint:** `https://api.urlmeta.org`  
**Requires Key:** Yes  
**Parameters:**
- `url` (string, required) - Target URL
- `key` (string, required) - API key
- `format` (string) - Output format (e.g., json)

### Link-Preview-JS
**Description:** Node.js library for metadata extraction (server-side use).  
**API Endpoint:** `https://github.com/ospfranco/link-preview-js`  
**Requires Key:** No  
**Parameters:** None (server-side, requires URL in code)

### URL Metadata
**Description:** Node.js module for fetching metadata from URLs.  
**API Endpoint:** `https://github.com/level-2/url-metadata`  
**Requires Key:** No  
**Parameters:** None (server-side, requires URL in code)

## DNS & WHOIS

APIs for DNS resolution and WHOIS lookups.

### crt.sh
**Description:** Queries SSL certificate details for a domain.  
**API Endpoint:** `https://crt.sh`  
**Requires Key:** No  
**Parameters:**
- `q` (string, required) - Domain or pattern to search

### Google DNS Resolver
**Description:** Resolves DNS records (A, AAAA, TXT, etc.) for a domain.  
**API Endpoint:** `https://dns.google.com/resolve`  
**Requires Key:** No  
**Parameters:**
- `name` (string, required) - Target domain
- `type` (string) - Record type (e.g., A, AAAA, TXT)

### JsonWhoisAPI
**Description:** Provides WHOIS data for domains or IPs.  
**API Endpoint:** `https://jsonwhoisapi.com/api/v1`  
**Requires Key:** Yes  
**Parameters:**
- `identifier` (string, required) - Domain or IP
- `api_key` (string, required) - API key

### WhoisXML API
**Description:** Detailed WHOIS lookup for domain information.  
**API Endpoint:** `https://whoisxmlapi.com/whoisserver/WhoisService`  
**Requires Key:** Yes  
**Parameters:**
- `domainName` (string, required) - Target domain
- `apiKey` (string, required) - API key
- `outputFormat` (string) - Output format (e.g., JSON)

### Cloudflare DNS
**Description:** Resolves DNS records with JSON output.  
**API Endpoint:** `https://cloudflare-dns.com/dns-query`  
**Requires Key:** No  
**Parameters:**
- `name` (string, required) - Target domain
- `type` (string) - Record type (e.g., A, AAAA)

### DNSlytics
**Description:** Provides DNS and domain information.  
**API Endpoint:** `https://dnslytics.com/api/v1`  
**Requires Key:** Yes  
**Parameters:**
- `domain` (string, required) - Target domain
- `token` (string, required) - API token

### HackerTarget DNS Lookup
**Description:** Free DNS query tool for domain records.  
**API Endpoint:** `https://api.hackertarget.com/dnslookup`  
**Requires Key:** No  
**Parameters:**
- `q` (string, required) - Target domain

## Headers & Tech Stack

APIs for inspecting HTTP headers and website technology stacks.

### httpbin Headers
**Description:** Returns request headers in JSON format for testing.  
**API Endpoint:** `https://httpbin.org/headers`  
**Requires Key:** No  
**Parameters:** None (returns headers of the request)

### BuiltWith
**Description:** Identifies technologies used by a website.  
**API Endpoint:** `https://builtwith.com/api/v19`  
**Requires Key:** No  
**Parameters:**
- `website` (string, required) - Target domain (in path)

### Wappalyzer
**Description:** Detects technologies used on websites.  
**API Endpoint:** `https://api.wappalyzer.com/lookup/v2`  
**Requires Key:** Yes  
**Parameters:**
- `urls` (string, required) - Target URLs
- `api_key` (string, required) - API key

### WhatRuns
**Description:** Identifies website tech stack and plugins.  
**API Endpoint:** `https://api.whatruns.com/v1`  
**Requires Key:** Yes  
**Parameters:**
- `url` (string, required) - Target URL
- `api_key` (string, required) - API key

### Netcraft
**Description:** Analyzes website headers and hosting details.  
**API Endpoint:** `https://toolbar.netcraft.com/site_report`  
**Requires Key:** No  
**Parameters:**
- `url` (string, required) - Target URL

## Social Media & Content

APIs for social media metadata and content previews.

### Firebase Dynamic Links
**Description:** Generates social media previews with metadata.  
**API Endpoint:** `https://firebasedynamiclinks.googleapis.com/v1`  
**Requires Key:** Yes  
**Parameters:**
- `link` (string, required) - Target URL
- `apiKey` (string, required) - API key
- `sd` (string) - Description
- `st` (string) - Title
- `si` (string) - Image URL

### Twitter Card Validator
**Description:** Validates Twitter Card metadata for URLs.  
**API Endpoint:** `https://cards-dev.twitter.com/validator`  
**Requires Key:** No  
**Parameters:**
- `url` (string, required) - Target URL

### Facebook Sharing Debugger
**Description:** Tests Open Graph metadata for social sharing.  
**API Endpoint:** `https://graph.facebook.com`  
**Requires Key:** No  
**Parameters:**
- `url` (string, required) - Target URL

### LinkedIn Post Inspector
**Description:** Inspects URL metadata for LinkedIn sharing.  
**API Endpoint:** `https://www.linkedin.com/post-inspector/inspect`  
**Requires Key:** No  
**Parameters:**
- `url` (string, required) - Target URL

### Embedly
**Description:** Extracts rich media and metadata for embeds.  
**API Endpoint:** `https://api.embed.ly/1/oembed`  
**Requires Key:** Yes  
**Parameters:**
- `url` (string, required) - Target URL
- `key` (string, required) - API key
- `format` (string) - Output format (e.g., json)

## Security & Validation

APIs for checking URL safety and validity.

### VirusTotal
**Description:** Scans URLs for malware and threats.  
**API Endpoint:** `https://www.virustotal.com/vtapi/v2/url/report`  
**Requires Key:** Yes  
**Parameters:**
- `url` (string, required) - Target URL
- `api_key` (string, required) - API key

### Google Safe Browsing
**Description:** Checks URLs against Google's threat database.  
**API Endpoint:** `https://safebrowsing.googleapis.com/v4/threatMatches:find`  
**Requires Key:** Yes  
**Parameters:**
- `client.clientId` (string, required) - Client ID
- `client.clientVersion` (string, required) - Client version
- `threatInfo.threatEntries.url` (string, required) - Target URL
- `key` (string, required) - API key

### URLScan.io
**Description:** Scans and analyzes URLs for security risks.  
**API Endpoint:** `https://urlscan.io/api/v1`  
**Requires Key:** Yes  
**Parameters:**
- `url` (string, required) - Target URL
- `api_key` (string, required) - API key
- `visibility` (string) - Scan visibility (e.g., public)

### Sucuri SiteCheck
**Description:** Checks websites for malware and vulnerabilities.  
**API Endpoint:** `https://sitecheck.sucuri.net/api/v3`  
**Requires Key:** No  
**Parameters:**
- `scan` (string, required) - Target URL

### PhishTank
**Description:** Identifies phishing URLs.  
**API Endpoint:** `https://checkurl.phishtank.com/checkurl`  
**Requires Key:** No  
**Parameters:**
- `url` (string, required) - Target URL

## Performance & Analytics

APIs for analyzing website performance and metrics.

### WebPageTest
**Description:** Measures website performance metrics.  
**API Endpoint:** `https://www.webpagetest.org/runtest.php`  
**Requires Key:** No  
**Parameters:**
- `url` (string, required) - Target URL
- `k` (string, optional) - API key for advanced features

### PageSpeed Insights
**Description:** Analyzes website speed and optimization.  
**API Endpoint:** `https://www.googleapis.com/pagespeedonline/v5/runPagespeed`  
**Requires Key:** Yes  
**Parameters:**
- `url` (string, required) - Target URL
- `key` (string, required) - API key
- `strategy` (string) - Analysis strategy (e.g., mobile, desktop)

### GTmetrix
**Description:** Provides performance scores and recommendations.  
**API Endpoint:** `https://gtmetrix.com/api/0.1/test`  
**Requires Key:** Yes  
**Parameters:**
- `url` (string, required) - Target URL
- `api_key` (string, required) - API key
- `browser` (string, optional) - Browser type

### Pingdom Tools
**Description:** Tests website load times and availability.  
**API Endpoint:** `https://tools.pingdom.com/api/2.1`  
**Requires Key:** No  
**Parameters:**
- `url` (string, required) - Target URL

## Contributing

Want to add a new API or improve this list? Please submit a pull request! Ensure APIs are functional, provide a valid example URL, and include relevant query parameters.

## License

This repository is licensed under the [MIT License](LICENSE).
