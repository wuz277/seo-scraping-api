# The Complete Guide to Web Scraping API for PHP: How to Send Your First Request? Which Plan Fits Your Project? Is ScraperAPI Worth It? How to Handle CAPTCHAs and Geo-Restrictions? (With Verified Discount Codes and Full Plan Breakdown)

PHP gets a lot of unfair hate, but it still runs a huge chunk of the web — WordPress alone powers over 40% of all sites. So when you need to pull product prices, monitor competitors, scrape SERPs, or feed an LLM pipeline with fresh data, doing it from inside a PHP codebase is a very real scenario. The problem is that "web scraping api for php" as a search usually leads you to one of two dead ends: a tutorial that shows you how to parse a static HTML table with SimpleHTMLDOM (cute, but useless the moment a site loads content with JavaScript), or a generic listicle that names ten APIs without showing you a single line of PHP.

This article tries to do something more useful. It walks through what a web scraping API actually replaces in a PHP workflow, how to wire one up in a real script, where the costs hide, and which plan makes sense for which kind of project. The product used as the working example is ScraperAPI, one of the longer-running scraping APIs with an official PHP SDK and three different integration paths. Discount codes valid for 2026 are listed near the end, along with a full plan-by-plan comparison.

## Why a Web Scraping API for PHP Beats Rolling Your Own Scraper

A naive PHP scraper is short and feels elegant. You fire up cURL, fetch a URL, load the HTML into a `DOMDocument`, run some XPath, and you're done. Then reality arrives. The target site is behind Cloudflare. The prices only render after JavaScript executes. The server returns Spanish content because your hosting provider's IP is in Madrid. You get rate-limited on the third request. Each of those problems is a rabbit hole: rotating proxies, headless browser management, CAPTCHA solvers, fingerprint spoofing, retry logic with backoff.

A web scraping API collapses all of that into a single endpoint. You send a URL, the API worries about the proxy rotation, the JavaScript rendering, the CAPTCHA handling, and the geo-targeting. You get back clean HTML or structured JSON. For a PHP developer, this is the difference between maintaining a fragile scraping side-project and shipping a data pipeline that survives Monday morning traffic.

> The core insight: a scraping API is not a "library you install." It is an infrastructure service that takes on the part of scraping nobody enjoys — the unblocking, the rendering, the rotation — and lets you focus on parsing and storing the data.

## Three Ways to Integrate a Scraping API with PHP

ScraperAPI exposes three integration paths, all of which work from PHP. Which one you pick depends on whether you want to rewrite your existing scraper or start fresh.

### 1. The API Endpoint (Simplest, Best for New Scripts)

You send a normal HTTP request to `api.scraperapi.com` with your API key and target URL as query parameters. From PHP this is just a cURL call, or a Guzzle request, or anything that can issue a GET.

php
<?php
$apiKey = 'YOUR_API_KEY';
$targetUrl = 'https://www.example.com/products';
$endpoint = "http://api.scraperapi.com/?api_key={$apiKey}&url=" . urlencode($targetUrl) . "&country_code=us&render=true";

$ch = curl_init($endpoint);
curl_setopt($ch, CURLOPT_RETURNTRANSFER, true);
$html = curl_exec($ch);
curl_close($ch);

// Now parse $html with your favorite library — SimpleHTMLDOM, DOMDocument, Symfony DomCrawler, etc.


### 2. The Official PHP SDK (Cleanest for Composer-Based Projects)

ScraperAPI publishes an SDK on Packagist at `scraperapi/sdk`. If your project is already on Composer (most modern PHP projects are), this is the cleanest route.

bash
composer require scraperapi/sdk


The SDK wraps the API endpoint so you don't have to assemble URL strings by hand, and it handles things like retry and response inspection in a more idiomatic way.

### 3. The Proxy Port (Best for Migrating an Existing Scraper)

If you already have a PHP scraper that uses Guzzle, Goutte, or even raw cURL with a proxy, you don't have to rewrite it. Point your existing proxy config at ScraperAPI's proxy port and every request flows through their infrastructure automatically.

php
// Replace your existing proxy line with this:
$proxy = 'http://scraperapi:YOUR_API_KEY@proxy-server.scraperapi.com:8001';


This is the migration path that surprises people. You keep all your parsing code, your DOMCrawler filters, your pagination logic — you only swap the proxy.

## A Working Example: Scraping an Ecommerce Page with PHP and ScraperAPI

Below is a stripped-down real example, modeled on the kind of script a small ecommerce team might run to track competitor pricing. It uses Goutte (a Symfony-based scraping library) for the HTTP + parsing, with ScraperAPI as the request layer.

php
<?php
require 'vendor/autoload.php';

use Goutte\Client;

$client = new Client();

// Route the request through ScraperAPI with US geotargeting so we see
// the same prices a US shopper would see.
$scraperApiUrl = 'http://api.scraperapi.com?api_key=YOUR_API_KEY'
    . '&url=' . urlencode('https://www.example-store.com/women-t-shirts')
    . '&country_code=us'
    . '&render=true'; // enable JS rendering if the prices load dynamically

$crawler = $client->request('GET', $scraperApiUrl);

$crawler->filter('.product-item__bottom')->each(function ($node) {
    $name  = $node->filter('.product-item-name-js')->text();
    $price = $node->filter('.product-price-js')->text();
    $link  = $node->filter('a.product-item-name-js')->attr('href');

    // Push to CSV, database, queue — your call.
    echo "{$name} — {$price} — {$link}\n";
});


Notice the `country_code=us` parameter. That single argument is the difference between getting a Spanish-language version of the page (because your server is in Spain) and getting the US storefront with US prices. Doing this without a scraping API would mean sourcing your own US residential proxies and managing rotation yourself.

## The Hard Problems a Scraping API Solves for PHP Developers

Here is where the value of paying for an API becomes obvious. Each row in the table below is a problem that would cost you days to solve from scratch in PHP.

| Problem | What It Looks Like | How the API Handles It |
|---|---|---|
| JavaScript-rendered content | cURL returns HTML with empty `<div>` placeholders where the data should be | `render=true` runs a headless browser server-side and returns the post-render DOM |
| Geo-restricted content | Site returns a different language, currency, or "not available in your region" | `country_code=us` (or any of dozens of supported countries) routes through a residential proxy in that country |
| Cloudflare / Datadome / PerimeterX | You get a 403, a CAPTCHA challenge page, or a JS challenge | Bypass mechanisms run server-side; cost is 10 extra credits per bypass |
| IP bans from heavy scraping | Your server IP gets blocked after a few hundred requests | Requests rotate across millions of residential and datacenter IPs automatically |
| LinkedIn, Amazon, Google | These sites have custom anti-bot logic that breaks generic scrapers | Dedicated scraping logic per domain (cost varies — see credit table below) |

## How ScraperAPI's Credit System Actually Works

Pricing on ScraperAPI is credit-based, not bandwidth-based, which makes budgeting easier — but the credit cost per request varies a lot depending on what you're scraping. A "standard page request" costs 1 credit. Anything harder costs more.

**Domain-based credit multipliers:**

| Domain Type | Credits per Request |
|---|---|
| Normal / flat pages | 1 |
| Ecommerce (Amazon) | 5 |
| SERP (Google, Bing and subdomains) | 25 |
| Social (LinkedIn) | 30 |
| Cloudflare / Datadome / PerimeterX / Cloudflare Turnstile bypass | 10 |

**Parameter-based credit costs (stacked on top of the domain cost):**

| Parameter | Extra Credits per Request |
|---|---|
| `render=true` (JavaScript rendering) | +10 |
| `premium=true` (premium proxy) | +10 |
| `premium=true` + `render=true` | 25 (combined) |
| `screenshot=true` | +10 |
| `ultra_premium=true` (paid plans only) | 30 |
| `ultra_premium=true` + `render=true` | 75 |
| `country_code`, `session_number`, `device_type`, `wait_for_selector`, `output_format`, `autoparse` | 0 (free) |

The takeaway: scraping a normal page once is cheap. Scraping Amazon with a headless browser is 5 + 10 = 15 credits. Scraping LinkedIn with premium proxies and JS rendering is 30 + 25 = 55 credits. Before running a big job, hit the `https://api.scraperapi.com/account/urlcost` endpoint (or the in-dashboard Domain Multiplier) with your target URL to see the exact cost.

## Full Plan Comparison: Every ScraperAPI Plan Side by Side

ScraperAPI's pricing runs from a permanent free tier up to a custom Enterprise plan. The table below covers every plan currently shown on the official pricing page — no omissions.

| Plan | Price (monthly) | API Credits / mo | Concurrent Threads | Geotargeting | Analytics Dashboard | JS Rendering | Pay-As-You-Go | Get Started |
|---|---|---|---|---|---|---|---|---|
| **Free** | $0 | 1,000 (5,000 in first 7 days) | 5 | Limited | Basic | Limited | No |  [Start free](https://www.scraperapi.com/pricing/?fp_ref=coupons) |
| **Hobby** | $49 / mo | 100,000 | 20 | US & EU | Up to 30 days | Yes | No |  [Choose Hobby](https://www.scraperapi.com/pricing/?fp_ref=coupons) |
| **Startup** | $149 / mo | 1,000,000 | 50 | US & EU | Up to 30 days | Yes | No |  [Choose Startup](https://www.scraperapi.com/pricing/?fp_ref=coupons) |
| **Scaling** (most popular) | $475 / mo | 5,000,000 | 200 | Global | Unlimited | Yes | Yes |  [Choose Scaling](https://www.scraperapi.com/pricing/?fp_ref=coupons) |
| **Professional** | $975 / mo | 10,500,000 | 300 | Global | Unlimited | Yes | Yes |  [Choose Professional](https://www.scraperapi.com/pricing/?fp_ref=coupons) |
| **Advanced** | $1,975 / mo | 21,500,000 | 500 | Global | Unlimited | Yes | Yes |  [Choose Advanced](https://www.scraperapi.com/pricing/?fp_ref=coupons) |
| **Enterprise** | Contact sales | 22,000,000+ | 500+ | Global + Ultra Premium | Unlimited | Yes | Yes |  [Talk to sales](https://www.scraperapi.com/pricing/?fp_ref=coupons) |

A few notes the table doesn't capture:

- All paid plans can be billed annually for a discount.
- The Free plan gives you 1,000 credits per month forever, plus a 7-day trial window with 5,000 credits when you first sign up — enough to actually test a real workload, not just ping a homepage.
- Scaling, Professional, Advanced, and Enterprise all support **Pay-As-You-Go** with a configurable spending cap, so you don't get a surprise bill if a job runs larger than expected.
- There's a 7-day no-questions-asked refund policy on paid plans, and you can cancel any time from the dashboard.

## How to Pick the Right Plan for a PHP Project

The right plan depends almost entirely on what you're scraping and how often.

**You're a student or testing a prototype.** Start on the Free plan. 1,000 credits per month is enough to scrape a few hundred static pages or a couple dozen JS-rendered ones. If you blow through that, the 7-day trial window gives you 5,000 credits to test at real scale before committing any money. 👉 [Grab the free trial here](https://www.scraperapi.com/?fp_ref=coupons).

**You're a solo developer or running a small side project.** Hobby at $49/month is the natural fit. 100,000 credits is enough for a daily scrape of a few thousand static pages, or a few thousand rendered requests. If most of your targets are Amazon or SERP-heavy, do the credit math first — Amazon pages cost 5 credits each, so 100K credits is roughly 20K Amazon scrapes.

**You're an agency or running multiple client jobs.** Startup at $149/month gives you 1,000,000 credits and 50 concurrent threads. The concurrency bump matters more than people realize — at 50 threads, a 10,000-URL job finishes in minutes instead of hours.

**You're scraping at production scale.** Scaling at $475/month is the plan ScraperAPI itself marks as most popular, and for good reason. 5,000,000 credits, 200 concurrent threads, global geotargeting (not just US/EU), unlimited analytics retention, and Pay-As-You-Go as a safety net. This is where the price-per-credit curve really starts bending in your favor.

**You're past 5M credits a month.** Professional ($975) and Advanced ($1,975) are linear extensions of Scaling — more credits, more threads, same feature set. Enterprise is custom-priced and adds dedicated support, Slack access, and Ultra Premium proxy pools for the hardest targets.

## Verified Discount Codes for 2026

If you're going to subscribe, use one of these codes at checkout. They have been verified across multiple coupon aggregators and the official affiliate program.

| Code | Discount | Applies To |
|---|---|---|
| `DATALOVER` | 10% off | All subscription plans |
| `ANWAR10` | 10% off | All subscription plans |
| `ARCHANA` | 10% off | Monthly subscriptions |

These stack on top of any annual billing discount. The cleanest path is to pick your plan, switch to annual billing, then apply the code — that combination usually yields the lowest effective price-per-credit. 👉 [Apply the discount on the pricing page](https://www.scraperapi.com/pricing/?fp_ref=coupons).

## Real-World Performance: Where ScraperAPI Actually Lands

Independent benchmarks matter more than marketing copy. In a recent multi-API comparison run by Scrape.do across seven hard targets (Amazon, Indeed, GitHub, Zillow, Capterra, Google, and X/Twitter), ScraperAPI posted a 72.57% average success rate at 5.6 seconds average response time, with a starting price of $49/month and an average cost of $4.25 per 1,000 requests.

That success-rate number is honest and worth engaging with directly. ScraperAPI is faster than average on response time and competitive on price, but on the very hardest targets (the ones protected by aggressive custom WAFs) it sits in the middle of the pack — not the top. Providers like Bright Data, Scrape.do, and ScrapingBee posted higher success rates in that same benchmark, though usually at higher effective cost-per-1K.

What that means in practice:

- **For mainstream scraping** — ecommerce pages, SERPs, news, blogs, real estate listings, job boards that aren't behind aggressive anti-bot — ScraperAPI's success rate is comfortably high and the cost-per-credit is one of the best in the industry.
- **For the very hardest targets** — LinkedIn at scale, heavy-X/Twitter scraping, sites with rotating Datadome configs — expect to use retries and budget a higher effective credit cost. The Pay-As-You-Go option on Scaling and above exists precisely for this.
- **For PHP developers specifically**, ScraperAPI has a genuine edge most comparison articles skip: it ships an official PHP SDK on Packagist, plus a documented proxy-port integration, plus working PHP code examples in its official blog. Most competitors offer Python and Node.js first and leave PHP developers to glue things together with cURL.

If your PHP project needs scraping and you want a vendor that takes PHP seriously as an integration target, that combination of SDK + proxy port + working PHP examples is a real differentiator — and worth weighting alongside raw success-rate numbers.

## Common PHP Use Cases That Fit ScraperAPI Well

A few patterns where the math works out particularly well:

1. **Ecommerce price monitoring.** Pull competitor product pages daily, parse prices into a MySQL table, alert on changes. Amazon scrapes cost 5 credits each, so even the Hobby plan covers thousands of products per month.
2. **SERP tracking for SEO clients.** Google and Bing scrape at 25 credits each. The Startup plan's 1M credits covers roughly 40K SERP scrapes per month — enough for a small SEO agency's client roster.
3. **Real estate listing aggregation.** Most property sites render listings with JavaScript, so `render=true` (10 credits) plus the page cost (1 credit) puts each scrape at 11 credits. The Scaling plan handles this comfortably.
4. **Feeding LLM pipelines.** Pull clean HTML or use the `autoparse=true` flag to get structured JSON, then feed it into a LangChain-style pipeline. PHP isn't the obvious language for LLM work, but if your existing data plumbing is in PHP, the API endpoint approach drops in cleanly.
5. **Job board scraping.** Indeed, Glassdoor, and similar boards are common ScraperAPI targets. The `country_code` parameter is essential here — job listings are heavily geo-filtered.

## Getting Started: A 5-Minute Path from Zero to First Scrape

If you want to test this with zero commitment, the path is:

1. Sign up for a free account — you get 1,000 credits per month ongoing, plus 5,000 credits in the first 7 days. 👉 [Start here](https://www.scraperapi.com/?fp_ref=coupons).
2. Grab your API key from the dashboard.
3. Pick an integration method — the API endpoint is fastest to try; the PHP SDK is cleanest for Composer projects; the proxy port is best if you're migrating an existing scraper.
4. Test your target URL in the in-dashboard API Playground before running it at scale. The playground shows you the exact credit cost and the response.
5. If the free credits cover your use case, great. If not, pick a paid plan, apply a discount code (`DATALOVER`, `ANWAR10`, or `ARCHANA` for 10% off), and switch to annual billing for the deepest discount.

The whole loop — from signup to first successful scrape of a JavaScript-rendered page with US geo-targeting — is genuinely under five minutes. That's the real case for using a web scraping API for PHP: not that you couldn't build all of this yourself, but that you'd rather spend those days on the parsing, the storage, and the analysis than on the unblocking.
