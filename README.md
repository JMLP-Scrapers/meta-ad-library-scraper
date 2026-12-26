# Meta Ad Library Scraper: Facebook and Instagram ads in Python

[![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/JMLP-Scrapers/meta-ad-library-scraper/blob/main/meta-ad-library-scraper.ipynb)
[![Run on Apify](https://img.shields.io/badge/Run%20on-Apify-17694a)](https://apify.com/jmlp/meta-ad-library-scraper?fpr=cmykew)

Get the ads any company runs on Facebook and Instagram, or every ad that mentions a keyword, and analyze them in a Jupyter notebook. The [Meta Ad Library Scraper](https://apify.com/jmlp/meta-ad-library-scraper?fpr=cmykew) on Apify collects the ads. The notebook here starts it through the Apify API and turns the result into charts.

![Example chart made with the Meta (Facebook & Instagram) Ads Library Scraper](chart.png)

*Chart from the example data in this repository, collected on 26 December 2026.*

## What you can find out

- Who advertises for your keyword, and how many ads each company runs
- Which formats and buttons are most common
- Which ads have been running for months
- When competitors started new campaigns

## Try it

**In your browser:** [open the notebook in Google Colab](https://colab.research.google.com/github/JMLP-Scrapers/meta-ad-library-scraper/blob/main/meta-ad-library-scraper.ipynb) and choose *Runtime > Run all*. Press Enter when it asks for a token and it uses the example data.

**On your computer** (Python 3.11 or newer):

```bash
git clone https://github.com/JMLP-Scrapers/meta-ad-library-scraper.git
cd meta-ad-library-scraper
pip install -r requirements.txt
jupyter lab meta-ad-library-scraper.ipynb
```

To collect your own data, create an [Apify account](https://console.apify.com/sign-up?fpr=cmykew) and paste your [API token](https://console.apify.com/settings/integrations) when the notebook asks for it. The code here is free. Runs on Apify use your Apify credit. The free plan gets new credit every month, and the [Actor page](https://apify.com/jmlp/meta-ad-library-scraper?fpr=cmykew) shows the current price.

## Get the data with Python

You can also skip the notebook and call the Actor from your own code:

```python
from apify_client import ApifyClient

client = ApifyClient("YOUR_APIFY_TOKEN")

run = client.actor("jmlp/meta-ad-library-scraper").call(run_input={
    "keyword": "running shoes",
    "country": "US",
    "activeStatus": "active",
    "maxAds": 300,
})

for item in client.dataset(run.default_dataset_id).iterate_items():
    print(item)
```

This needs `apify-client` 3 or newer (`pip install "apify-client>=3"`).

## What you get

| Field | What it is |
| --- | --- |
| `page_name` | The advertiser |
| `snapshot.title`, `snapshot.body.text` | Headline and ad text |
| `snapshot.cta_text`, `snapshot.link_url` | Button and landing page |
| `snapshot.images`, `snapshot.videos` | Links to the images and videos |
| `start_date`, `end_date`, `is_active` | When the ad ran and whether it still does |
| `publisher_platform` | Facebook, Instagram, Threads, Messenger and others |

The [Actor page](https://apify.com/jmlp/meta-ad-library-scraper?fpr=cmykew) lists every field and shows a full example.

## Useful settings

| Setting | What it does |
| --- | --- |
| `keyword` | Words to search for in all ads |
| `pageIDs` | Page names, IDs or links, to get the ads of certain companies |
| `country` | Country code such as `US`, or `ALL` |
| `activeStatus` | `active`, `inactive` or `all` |
| `euTransparency` | Adds reach by country, age and gender for ads shown in the EU |
| `maxAds` | Stops after this many ads |

## What the example shows

- Almost half of the ads (48%) are videos. Another 22% are catalog ads, which Meta fills with products automatically (`DPA`).
- Three out of four ads (74%) use the "Shop now" button.
- 116 ads have been active for more than 90 days, and the oldest one for 767 days.

These numbers describe 263 ads collected on 26 December 2026, not the whole market.

## Questions

### Do I need the official Facebook Ad Library API?

No. In most countries the official API only covers political and social-issue ads. This scraper reads the public Ad Library website, so it gets every category and needs no Facebook account.

### Can I see how much a company spends?

Only for political and social-issue ads, because Meta does not publish spend for the rest. For ads shown in the EU, the UK or Brazil you can get the reach.

### Can I run it without code, or on a schedule?

Yes. Open the [Meta (Facebook & Instagram) Ads Library Scraper](https://apify.com/jmlp/meta-ad-library-scraper?fpr=cmykew) on Apify, fill in the form and press Start. You can schedule it there, download Excel, CSV or JSON files, and connect it to Make, Zapier, n8n or an AI assistant.

## More notebooks

- [TikTok Ad Library Scraper: TikTok ads by advertiser](https://github.com/JMLP-Scrapers/tiktok-ad-library-scraper)
- [Google Ads Transparency Center Scraper: competitor Google ads](https://github.com/JMLP-Scrapers/google-ads-transparency-center-scraper)
- [LinkedIn Ad Library Scraper: B2B ads and impressions](https://github.com/JMLP-Scrapers/linkedin-ad-library-scraper)
- [TikTok Creative Center Scraper: top-performing TikTok ads](https://github.com/JMLP-Scrapers/tiktok-creative-center-scraper)

## About

Made by the [JMLP](https://apify.com/jmlp?fpr=cmykew) team. Found a mistake or need another analysis? [Open an issue](https://github.com/JMLP-Scrapers/meta-ad-library-scraper/issues).

The code is under the [MIT license](LICENSE). The example data comes from public pages and belongs to its owners. Ads from pages that carry a person’s name are left out of the example. Check the terms of the website and the privacy rules that apply to you before you use the data.

This project is not affiliated with Meta. Links to Apify are affiliate links, so we may earn a commission if you sign up.
