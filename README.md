# Web Scraping Portfolio — Amizan Azim bin Ramli

> Corpus Linguist & Web Scraper · Social Media · News Outlets · Python

📧 amizanazimramli@gmail.com

---

## At a Glance

| | |
|---|---|
| **Corpus projects** | 3 |
| **Social media records collected** | 135,450+ |
| **News articles collected** | 5,324 |
| **Platforms scraped** | TikTok · Facebook · YouTube · Reddit |
| **News outlets scraped** | 12 |
| **Scraper tools built** | 6 |

---

## Projects

---

### 1. Social Media Hate Speech & Discourse Corpus

**Multi-platform comment collection · 8 topic categories · Bilingual Malay/English · Malaysia**

Scraped public comments and posts across TikTok, Facebook, YouTube, and Reddit on 8 distinct Malaysian socio-political topics. Each scraping run was saved as a numbered batch (raw + structured format), then consolidated per platform and topic. Each record is stored as a discrete file to support individual annotation workflows. The corpus captures organic code-switching between Malay and English.

**Dataset breakdown by topic & platform:**

| Topic | Platform(s) | Batches | Records |
|---|---|---|---|
| KK Mart controversy | TikTok | 13 | 18,421 |
| KK Mart controversy | Facebook | 13 | 12,106 |
| KK Mart controversy | YouTube | 8 | 2,392 |
| KK Mart controversy | Reddit | 6 | 1,488 |
| Immigrants discourse | Facebook | 1 | 12,743 |
| Balchin incident | Facebook | 1 | 4,150 |
| Defamation case (DFC) | Facebook | 2 | 2,334 |
| UiTM policy discourse | TikTok | 1 | 2,489 |
| Coarse language (Bahasa Kasar) | Facebook | 14 | 44,339 |
| Coarse language (Bahasa Kasar) | TikTok | 10 | 29,612 |
| Burning political issues | TikTok | 5 | 5,014 |
| Household issues | Facebook | 1 | 362 |
| **Total** | | | **135,450+** |

**Sample data (Immigrants discourse — Facebook, English):**

| # | Platform | Language | Comment |
|---|---|---|---|
| 1 | Facebook | English | *"Being half truth is not enough — spreading a one-sided story is not true journalism."* |
| 2 | Facebook | English | *"Our government did the best to ensure safety of all citizens and non-citizens. Get your facts right."* |
| 3 | Facebook | English/Malay | *"We are Malaysian... we keep our nation safe. If you want to come, come legally."* |

📥 [Download sample CSV](./samples/social_media_sample.csv)

**Tools:** `Python` `TikTok API` `Facebook API` `YouTube Data API` `Reddit PRAW` `Selenium` `Jupyter Notebook` `pandas` `openpyxl`

---

### 2. Scam Investment Website Corpus

**End-to-end scraping pipeline targeting fraudulent investment broker websites · LLM-assisted corpus cleaning**

Built a multi-stage automated pipeline to collect and clean a corpus of "About Us" content from fraudulent investment broker websites. The pipeline scraped 3,084 broker entries from a review aggregator, tested live domains via HTTP status checks, scraped "About Us" pages with screenshots, then used GPT-4.1-mini to strip boilerplate — preserving only meaningful linguistic content for discourse analysis.

**Pipeline stages:**

| # | Stage | Method | Output |
|---|---|---|---|
| 1 | Broker link collection | Selenium · BeautifulSoup · 154 pages | 3,084 entries |
| 2 | Domain subtitle extraction | Selenium scraping per broker page | 3,084 domains |
| 3 | Live URL status check | requests · HTTP status per domain | ~1,500 tested |
| 4 | "About Us" page scraping | Selenium · BeautifulSoup | 116 pages |
| 5 | Screenshot capture | Selenium headless Chrome | 164 images |
| 6 | LLM corpus cleaning | GPT-4.1-mini · regex pre-clean | 64,927 words |

**Sample data:**

| Domain | Claimed Location | Words | Excerpt |
|---|---|---|---|
| alphatradeai.com | Malta | 1,064 | *"Alpha Trade AI is committed to excellence, constantly innovating..."* |
| equinoxtrustltd.com | United Kingdom | 1,228 | *"Equinox Trust offers comprehensive asset management services..."* |
| global-tradepro.com | — | 1,214 | *"Global TradePro is a premier trading platform offering competitive spreads..."* |

📥 [Download sample CSV](./samples/scam_corpus_sample.csv)

**Tools:** `Python` `Selenium` `BeautifulSoup` `requests` `OpenAI API (GPT-4.1-mini)` `pandas` `Jupyter Notebook` `regex`

---

### 3. Multi-Outlet English News Corpus

**12 international news outlets · 5,324 articles · Academic discourse analysis**

Built 12 independent scrapers for major English-language news outlets, each tailored to that site's unique HTML structure, pagination, and anti-scraping behaviour. Outputs were standardised into a consistent schema — headline, full article body, date, word count, and URL — then merged for cross-outlet analysis. A standalone NYTimes scraper was version-controlled separately.

**Coverage by outlet:**

| Outlet | Region | Leaning | Articles |
|---|---|---|---|
| AP News | USA | Neutral | 1,606 |
| Fox News | USA | Right | 980 |
| Newsweek | USA | Centre | 905 |
| CBS News | USA | Centre-Left | 530 |
| BBC News | UK | Centre | 385 |
| The Guardian | UK | Centre-Left | 336 |
| Washington Post | USA | Centre-Left | 304 |
| WSJ | USA | Centre-Right | 298 |
| CNBC | USA | Centre | 150 |
| NYTimes | USA | Centre-Left | 119 |
| NBC News | USA | Centre-Left | 80 |
| Daily Mail | UK | Right | 31 |
| **Total** | | | **5,324** |

📥 [Download sample CSV](./samples/news_corpus_sample.csv)

**Tools:** `Python` `BeautifulSoup` `Scrapy` `Selenium / Playwright` `Jupyter Notebook` `pandas` `Git`

---

## Scraper Tools Built

| Tool | Type | Description |
|---|---|---|
| Reddit Scraper Bot | Streamlit app | PRAW-based subreddit search with live stop control and xlsx export |
| TikTok Scraper Interface | Streamlit app | TikTok Web API pagination by video ID, exports comments and metadata |
| Facebook Scraper | Jupyter Notebook | Facebook post & comment pipeline with cleaning and xlsx export |
| YouTube Scraper | Jupyter Notebook | YouTube Data API comment collection with deduplication |
| TikTok Scraper | Jupyter Notebook | TikTok comment extraction by keyword or video ID |
| NYTimes Scraper Module | Git repo | Standalone article scraper with headline, body, date, word count export |

---

## Skills & Tools

| Category | Details |
|---|---|
| **Web Scraping** | BeautifulSoup, Scrapy, Requests — pagination, rate-limiting, retry logic |
| **Browser Automation** | Selenium, Playwright — JS-rendered pages, infinite scroll, login flows |
| **API Integration** | TikTok Web API, YouTube Data API, Reddit PRAW, Facebook API |
| **Scraper UI** | Streamlit — browser-based scraping tools with live progress and controls |
| **Data Pipeline** | Raw → cleaned → annotated; xlsx, csv, txt with batch naming conventions |
| **Corpus Design** | Bilingual (Malay/English), topic-stratified, metadata-tagged |

---

*GitHub Pages · Updated 2026*
