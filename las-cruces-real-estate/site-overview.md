# Las Cruces Cash Home Buyers — Website Overview

**Last updated:** December 14, 2026

---

## Site Summary

| | |
|---|---|
| **Business Name** | Las Cruces Cash Home Buyers |
| **Domain** | [lascruceshomebuyers.com](https://lascruceshomebuyers.com) |
| **What It Does** | Lead generation website for our cash home buying business in Las Cruces and Dona Ana County, NM. Homeowners fill out a form or call us, and we make them a cash offer on their property. |
| **Phone** | (575) 222-8799 |
| **Email** | info@lascruceshomebuyers.com |
| **Total Pages** | 32 |

---

## Page Inventory

### Core Pages (7)

| Page | URL |
|---|---|
| Homepage | lascruceshomebuyers.com/ |
| How It Works | lascruceshomebuyers.com/how-it-works |
| About Us (David Washburn & Drew Heberer) | lascruceshomebuyers.com/about |
| Service Areas | lascruceshomebuyers.com/service-areas |
| FAQ | lascruceshomebuyers.com/faq |
| Contact Us | lascruceshomebuyers.com/contact |
| Reviews | lascruceshomebuyers.com/reviews |

### City / Area Pages (7)

Each targets "we buy houses in [city]" for local SEO.

| City | URL |
|---|---|
| Las Cruces | lascruceshomebuyers.com/we-buy-houses-las-cruces |
| Mesilla | lascruceshomebuyers.com/we-buy-houses-mesilla |
| Sunland Park | lascruceshomebuyers.com/we-buy-houses-sunland-park |
| Anthony | lascruceshomebuyers.com/we-buy-houses-anthony |
| Dona Ana | lascruceshomebuyers.com/we-buy-houses-dona-ana |
| Chaparral | lascruceshomebuyers.com/we-buy-houses-chaparral |
| Hatch | lascruceshomebuyers.com/we-buy-houses-hatch |

### Situation Pages (10)

Each targets homeowners in a specific selling situation.

| Situation | URL |
|---|---|
| Foreclosure | lascruceshomebuyers.com/sell-house-foreclosure-las-cruces |
| Inherited Property | lascruceshomebuyers.com/sell-inherited-house-las-cruces |
| Divorce | lascruceshomebuyers.com/sell-house-divorce-las-cruces |
| Sell As-Is (any condition) | lascruceshomebuyers.com/sell-house-as-is-las-cruces |
| Rental Property with Tenants | lascruceshomebuyers.com/sell-rental-property-tenant-las-cruces |
| Mobile Homes (Dona Ana County) | lascruceshomebuyers.com/we-buy-mobile-homes-dona-ana-county |
| NMSU Area Homes | lascruceshomebuyers.com/sell-house-cash-nmsu-area |
| Behind on Property Taxes | lascruceshomebuyers.com/sell-house-behind-on-taxes-las-cruces |
| Vacant / Abandoned House | lascruceshomebuyers.com/sell-vacant-house-las-cruces |
| Probate Property | lascruceshomebuyers.com/sell-house-probate-las-cruces |

### Blog Posts (7 — including the blog index)

Long-form guides that build authority and target informational keywords.

| Article | URL |
|---|---|
| Blog Index (lists all posts) | lascruceshomebuyers.com/blog |
| How to Sell an Inherited House in New Mexico | lascruceshomebuyers.com/blog/how-to-sell-inherited-house-new-mexico |
| New Mexico Foreclosure Timeline | lascruceshomebuyers.com/blog/new-mexico-foreclosure-timeline |
| How Cash Buyers Calculate Offers (Real Math) | lascruceshomebuyers.com/blog/how-cash-home-buyers-calculate-offers-las-cruces |
| 5 Ways to Avoid Foreclosure in Las Cruces | lascruceshomebuyers.com/blog/5-ways-avoid-foreclosure-las-cruces |
| Selling a House During Probate in NM | lascruceshomebuyers.com/blog/selling-house-during-probate-new-mexico |
| Las Cruces Housing Market 2027 Outlook | lascruceshomebuyers.com/blog/las-cruces-real-estate-market-2027 |

### Legal / Trust Pages (1)

| Page | URL |
|---|---|
| Privacy Policy | lascruceshomebuyers.com/privacy-policy |

---

## SEO Status

Every page on the site has been optimized for search engines. Here's what's in place:

| SEO Feature | Status |
|---|---|
| **Title tags** | Optimized to 45-60 characters on all 32 pages (prevents Google from cutting them off) |
| **Meta descriptions** | 120-160 characters on all pages (fills the Google search result snippet) |
| **JSON-LD structured data** | On every page — tells Google exactly what the page is (local business, service, blog post, FAQ, etc.) |
| **Open Graph meta tags** | On every page — controls how links look when shared on Facebook, iMessage, etc. |
| **Sitemap** | sitemap.xml with all 32 pages, submitted at lascruceshomebuyers.com/sitemap.xml |
| **robots.txt** | Allows all search engines full access, points to the sitemap |
| **Canonical URLs** | Every page has a canonical tag with the clean URL (no .html extension) |
| **One H1 per page** | Every page has exactly one main heading, keyword-optimized |
| **Internal linking** | Every page links to related pages throughout the site |
| **Blog content** | 6 long-form articles (800-2,000+ words each) targeting informational NM real estate keywords |

---

## Lead Capture Forms

The site has **3 forms** that collect leads through Netlify Forms:

| Form Name | Location | Fields |
|---|---|---|
| `cash-offer-hero` | Homepage (hero section at the top) | Name, phone, email, address, bedrooms, bathrooms, condition, situation, timeline, notes |
| `cash-offer` | Homepage (lower section) | Name, phone, email, address |
| `cash-offer-contact` | Contact page | Name, phone, email, address, plus additional fields |

### Email Notifications Setup (Action Required)

For form submissions to be emailed to us, **both** of these emails need to be added in the Netlify dashboard for **each** of the 3 form names:

- **drewheberer@gmail.com**
- **washburn.david01@gmail.com**

**How to set it up:**
1. Log into [app.netlify.com](https://app.netlify.com)
2. Go to your site > **Site settings** > **Forms** > **Form notifications**
3. Click **Add notification** > **Email notification**
4. Select the form name (e.g., `cash-offer-hero`)
5. Enter the email address
6. Repeat for all 3 forms x 2 email addresses = **6 notifications total**

---

## Tech Stack

| Component | Detail |
|---|---|
| **Code** | Static HTML, CSS, and JavaScript — no frameworks, no build step |
| **Hosting** | Netlify (free tier works fine for this site) |
| **Domain** | lascruceshomebuyers.com |
| **Source Code** | GitHub repo: `brightsiide-source/claude-skills` |
| **Branch** | `claude/las-cruces-real-estate-site-6e6UC` |
| **Auto-deploy** | When connected to Netlify via GitHub, every push to the branch auto-deploys the site |
| **Forms** | Netlify Forms (built into Netlify, no third-party form service needed) |
| **Fonts** | Google Fonts (Inter + Playfair Display) |
| **Color Scheme** | NMSU Crimson — dark red primary, gold accent |

---

## What's Next / Recommendations

### High Priority

1. **Standardize footer links across all pages** — Right now, some pages are missing links to the FAQ, Service Areas, Blog, and newer situation pages in their footer. This hurts internal linking (Google uses these to discover pages). All 32 pages should have the same complete footer.

2. **Submit sitemap to Google Search Console** — Go to [search.google.com/search-console](https://search.google.com/search-console), select the property, go to **Sitemaps**, and submit `https://lascruceshomebuyers.com/sitemap.xml`. This tells Google about all 32 pages and speeds up indexing.

3. **Monitor indexing** — Check Search Console weekly to see which pages are indexed. We went from 16 to 32 pages — Google needs time to crawl and index the new ones. If pages aren't getting indexed after 2-3 weeks, use the **URL Inspection** tool to request indexing manually.

### Ongoing

4. **Publish 1-2 new blog posts per month** — Google rewards sites that add fresh content consistently. Good topics: NM water rights when selling, how to sell a house with code violations, Las Cruces neighborhood guides, seasonal market updates.

5. **Collect and add real reviews** — The reviews page currently has illustrative stories. As you close deals, ask sellers for a testimonial and add it. Real reviews with real names build trust with both Google and visitors.

6. **Add Google Business Profile link** — Once you have a Google Business Profile set up, link it from the site. This is a major local SEO signal.

---

## Quick Stats

- **32 total pages** targeting 50+ keyword variations
- **10 situation-specific landing pages** for different seller types
- **7 city/area pages** covering all of Dona Ana County
- **6 long-form blog articles** on NM real estate law and market conditions
- **3 lead capture forms** across the site
- **All pages SEO-optimized** with structured data, meta tags, and internal linking
