## 🤖 [Informa Markets Exhibitor List Scraper V3](https://apify.com/skython/informa-markets-exhibitor-list-scraper-3)

Simple web scraper for extracting exhibitor data from trade show exhibitor lists provided by **Informa Markets**. Easily scrape company profiles including **company details, websites, social media links, product categories, and more**. 

Ideal for **B2B lead generation, market research, event networking, and competitive analysis**. Supports multiple **Informa Markets** exhibition websites with a consistent HTML structure.

> [Apify](https://apify.com/) is a cloud platform and marketplace for web scraping and automation tools.

---

## Contents

- [Features](#features)

- [Use Cases](#use-cases)

- [Supported Website Structure](#supported-website-structure)

- [Supported Informa Markets Events (Exhibitor Lists)](#supported-informa-markets-events-exhibitor-lists)

- [Testing Exhibitor List URLs](#testing-exhibitor-list-urls-for-free)

- [Exhibitor List Scraper - All-In-One Version](#exhibitor-list-scraper---all-in-one-version)

- [Data Fields](#data-fields)

- [Example Output](#example-output)

- [My Other Exhibitor List Scrapers](#my-other-exhibitor-list-scrapers)

---

## Features

- Scrape all exhibitor profiles from supported Informa Markets event websites

- Extract detailed data from every exhibitor profile page

- Company primary information (address, email, phone, website)

- Social media links (LinkedIn, Facebook, Twitter, YouTube)

- Product categories with full hierarchical structure

- Two output formats (Single-Row & Multi-Row)

- Multi-Row format for Excel-friendly product category filtering

- Export to JSON, CSV, and Excel

---

## Use Cases

- **B2B Lead Generation:** Build targeted contact lists for marketing and sales outreach. 

- **Market Research:** Analyze exhibitors by product categories, brands, and sectors.  

- **Event Networking:** Familiarize yourself with exhibitors before attending trade fairs.  

- **Competitive Analysis:** Track competitor participation and product focus areas.

---

## Supported Website Structure

- This scraper is designed to extract data from exhibitor directories with the same HTML structure as the supported Informa Markets exhibitor lists below.

- Take a look at some of the event websites from the below list. Your event website URL might be in that list.

- If you are not sure about if this actor is capable of scraping your event URL, test it with [**Exhibitor List Scrapers URL Tester**](https://apify.com/skython/exhibitor-list-scrapers-router) actor.

---

## Supported Informa Markets Events (Exhibitor Lists)

> The following partial list includes Informa Markets exhibitor directory URLs that have been tested so far. Other Informa Markets events or different events with the same website structure may also be supported.

> Some event URLs may have been updated or canceled entirely; please check them before using.

- [Fi Europe 2026 Exhibitor List – exhibitors.figlobal.com/fie26/](https://exhibitors.figlobal.com/fie26/)

- [Fi Europe 2025 Exhibitor List – exhibitors.figlobal.com/fie25/](https://exhibitors.figlobal.com/fie25/)

- [Fi India 2026 Exhibitor List – exhibitors.figlobal.com/fii26/](https://exhibitors.figlobal.com/fii26/)

- [Fi India 2025 Exhibitor List – exhibitors.figlobal.com/fii25/](https://exhibitors.figlobal.com/fii25/)

- [Fi Asia Indonesia 2026 Exhibitor List – exhibitors.figlobal.com/2026fij/](https://exhibitors.figlobal.com/2026fij/)

- [CPHI Milan 2026 Exhibitor List – exhibitors.cphi.com/cpww26/](https://exhibitors.cphi.com/cpww26/)

- [CPHI India 2026 Exhibitor List – exhibitors.cphi.com/cpin26/](https://exhibitors.cphi.com/cpin26/)

- [CPHI Middle East 2026 Exhibitor List – exhibitors.cphi.com/cpme26/](https://exhibitors.cphi.com/cpme26/)

- [CPHI Americas 2026 Exhibitor List – exhibitors.cphi.com/cpam26/](https://exhibitors.cphi.com/cpam26/)

- [CPHI China 2026 Exhibitor List – exhibitors.cphi.com/cpch26/](https://exhibitors.cphi.com/cpch26/)

- [CPHI South East Asia 2026 Exhibitor List – exhibitors.cphi.com/cpsea26/](https://exhibitors.cphi.com/cpsea26/)

- [PMEC India 2026 Exhibitor List – exhibitors.cphi.com/pmin26/](https://exhibitors.cphi.com/pmin26/)

- [Pharmapack Paris 2027 Exhibitor List – exhibitors.cphi.com/ppfr27/](https://exhibitors.cphi.com/ppfr27/)

- [Vitafoods Europe 2026 Exhibitor List – exhibitors.vitafoods.eu.com/vfe26/](https://exhibitors.vitafoods.eu.com/vfe26/)

- [Vitafoods Europe 2025 Exhibitor List – exhibitors.vitafoods.eu.com/vfe25/](https://exhibitors.vitafoods.eu.com/vfe25/)

- [Vitafoods Europe 2027 Exhibitor List – exhibitors.vitafoods.eu.com/vfe27/](https://exhibitors.vitafoods.eu.com/vfe27/)

---

## Testing Exhibitor List URLs for FREE

- Since I have multiple exhibitor list scraper actors for different types of trade event websites, it might be hard to find the correct actor for your exhibitor list URL.

- Use [**Exhibitor List Scrapers URL Tester**](https://apify.com/skython/exhibitor-list-scrapers-router) actor to test your exhibitor list URLs **for FREE** and see which scraper can process them.

---

## Exhibitor List Scraper - All-In-One Version

- I also provide an **All-In-One** version that combines **my 30+ exhibitor list scrapers** into a single actor.

- Instead of searching for the correct scraper for each event URL, simply provide the event URL and the actor automatically selects the appropriate scraper.

- ➡️ [Exhibitor List Scraper - All-In-One](https://apify.com/skython/exhibitor-list-scraper)

---

## Data Fields

<table>
  <thead>
    <tr>
    <th><span style="font-size:14px;">Company</span></th>
    <th><span style="font-size:14px;">Social</span></th>
    <th><span style="font-size:14px;">Additional</span></th>
    </tr>
  </thead>
    <tbody>
        <tr>
            <td>Profile URL</td>
            <td>LinkedIn</td>
            <td>Hall Stands</td>
        </tr>
        <tr>
            <td>Company Name</td>
            <td>Facebook</td>
            <td>Product Categories</td>
        </tr>
        <tr>
            <td>Address</td>
            <td>Twitter / X</td>
            <td>Business Activities</td>
        </tr>
        <tr>
            <td>Website</td>
            <td>YouTube</td>
            <td>Sales Markets</td>
        </tr>
        <tr>
            <td>Email</td>
            <td></td>
            <td>Description</td>
        </tr>
        <tr>
            <td>Phone</td>
            <td></td>
            <td></td>
        </tr>
    </tbody>
</table>

<br>

---

## Example Output

```json
{
  "___exhibitor_profile_url": "https://www.ingredientsnetwork.com/249849",
  "__company_name": "Fonterra",
  "_company_address": "Eurocenter 13th Floor, Barbara Strozzilaan 388, Amsterdam, 1083 HN, Netherlands",
  "_company_country": "Netherlands",
  "_company_email": "fonterra.europe@fonterra.com",
  "_company_phone": "+31 20 7075 300",
  "_company_website": "https://www.fonterra.com",
  "_hall_stands": "30F8",
  "_social_url_linkedin": "https://www.linkedin.com/company/fonterra/",
  "_social_url_facebook": "https://www.facebook.com/Fonterra/",
  "_social_url_twitter": "https://twitter.com/fonterra",
  "_social_url_youtube": "https://www.youtube.com/channel/UCRH-kABPCXURf1BR28UQo3Q",
  "company_types": "Manufacturer: Ingredients / Additives",
  "primary_activities": "Manufacturer: Ingredients / Additives",
  "sales_markets": "Africa | Asia | Central/South America | Eastern Europe | Middle East | North America | Western Europe",
  "zone": "Health Ingredients",
  "description": "We are a New Zealand Co-operative made up of everyday good people who work together...",
  "product_categories": [
    {
      "title": "Finished Food Categories",
      "subcategories": [
        {
          "title": "Dairy"
        }
      ]
    },
    {
      "title": "Specialised Finished Products",
      "subcategories": [
        {
          "title": "Functional food"
        },
        {
          "title": "Protein products"
        }
      ]
    }
  ]
}
```

<br>

---

## My Other Exhibitor List Scrapers

- [Exhibitor List Scraper - All-In-One](https://apify.com/skython/exhibitor-list-scraper)

- [Koelnmesse Exhibitor List Scraper](https://apify.com/skython/koelnmesse-exhibitor-list-scraper)

- [Messe Frankfurt Exhibitor List Scraper](https://apify.com/skython/messe-frankfurt-exhibitor-list-scraper)

- [Map Your Show Exhibitor List Scraper](https://apify.com/skython/map-your-show-exhibitor-list-scraper)

- [Messe Düsseldorf Exhibitor List Scraper](https://apify.com/skython/messe-duesseldorf-exhibitor-list-scraper)

- [Xporience Exhibitor List Scraper](https://apify.com/skython/xporience-exhibitor-list-scraper)

- [Reed Expo Exhibitor List Scraper](https://apify.com/skython/reed-expo-exhibitor-list-scraper)

- [Messe München Exhibitor List Scraper](https://apify.com/skython/messe-muenchen-exhibitor-list-scraper)

- [Xporience Exhibitor List Scraper V2](https://apify.com/skython/xporience-exhibitor-list-scraper-2)

- [Nürnberg Messe Exhibitor List Scraper](https://apify.com/skython/nuernberg-messe-exhibitor-list-scraper)

- [GSMA MWC Exhibitor List Scraper](https://apify.com/skython/gsma-mwc-exhibitor-list-scraper)

- [Messe Berlin Exhibitor List Scraper](https://apify.com/skython/messe-berlin-exhibitor-list-scraper)

- [AFAG Messe Exhibitor List Scraper](https://apify.com/skython/afag-messe-exhibitor-list-scraper)

- [Messe Stuttgart Exhibitor List Scraper](https://apify.com/skython/messe-stuttgart-exhibitor-list-scraper)

- [Messe Essen Exhibitor List Scraper](https://apify.com/skython/messe-essen-exhibitor-list-scraper)

- [Informa Markets Exhibitor List Scraper](https://apify.com/skython/informa-markets-exhibitor-list-scraper)

- [Informa Markets Exhibitor List Scraper V2](https://apify.com/skython/informa-markets-exhibitor-list-scraper-2)

- [Ungerboeck Exhibitor List Scraper](https://apify.com/skython/ungerboeck-exhibitor-list-scraper)

- [A2Z Events Exhibitor List Scraper](https://apify.com/skython/a2z-events-exhibitor-list-scraper)

- [Deutsche Messe Exhibitor List Scraper](https://apify.com/skython/deutsche-messe-exhibitor-list-scraper)

- [Newfront Exhibitor List Scraper](https://apify.com/skython/newfront-exhibitor-list-scraper)

- [Goeshow Exhibitor List Scraper](https://apify.com/skython/goeshow-exhibitor-list-scraper)

- [EasyFairs Exhibitor List Scraper](https://apify.com/skython/easyfairs-exhibitor-list-scraper)

- [IEG Expo Exhibitor List Scraper](https://apify.com/skython/ieg-expo-exhibitor-list-scraper)

- [The Smarter E Exhibitor List Scraper](https://apify.com/skython/the-smarter-e-exhibitor-list-scraper)

- [Schall Messen Exhibitor List Scraper](https://apify.com/skython/schall-messen-exhibitor-list-scraper)

- [Messe München Exhibitor List Scraper V2](https://apify.com/skython/messe-muenchen-exhibitor-list-scraper-2)

- [Comexposium Exhibitor List Scraper](https://apify.com/skython/comexposium-exhibitor-list-scraper)

- [IME Events Exhibitor List Scraper](https://apify.com/skython/ime-events-exhibitor-list-scraper)

- [ANDMORE Exhibitor List Scraper](https://apify.com/skython/andmore-exhibitor-list-scraper)

- [Comexposium Exhibitor List Scraper V2](https://apify.com/skython/comexposium-exhibitor-list-scraper-2)