# Day 05 – Site comparison: WordPress vs new platform

Tested 1 December 2026, 5:42–5:43 pm (Sydney), with PageSpeed Insights, **mobile**. Lighthouse 13.6.0 emulated a Moto G Power on slow 4G.

## Scores and Core Web Vitals

| | meditrina.com.au | 924cocktail.co | urban-laundry-lcdc.vercel.app |
|---|---|---|---|
| Platform | WordPress (WooCommerce + Yoast) | WordPress (WooCommerce + Yoast) | New platform (Vercel) |
| **Performance** | **70** | **62** | **90** |
| Accessibility | 82 | 88 | 97 |
| Best Practices | 96 | 96 | 100 |
| SEO | 92 | 92 | 100 |
| Agentic Browsing | 2/4 | 2/3 | 2/2 |
| First Contentful Paint | 1.7 s | 1.9 s | 1.7 s |
| **Largest Contentful Paint (LCP)** ¹ | **7.9 s** | **8.6 s** | **3.6 s** |
| Total Blocking Time (TBT) ² | 120 ms | 430 ms | 0 ms |
| **Cumulative Layout Shift (CLS)** ¹ | **0.001** | **0.011** | **0.007** |
| Speed Index | 5.1 s | 4.1 s | 1.7 s |
| Real-user Core Web Vitals | No data | No data | No data |
| robots.txt | Found. Blocks only `/wp-admin/` and shop log/cart URLs. Sitemap listed. | Found. Same WordPress/Yoast rules as Meditrina. Sitemap listed. | None (404). Nothing is blocked, but no sitemap is pointed to. |

¹ Core Web Vital. Good results are LCP under 2.5 s and CLS under 0.1.
² TBT is the lab stand-in for the third Core Web Vital, INP (how quickly the page responds to a tap). INP can only be measured from real visitors.

**Notes**

- None of the three sites has enough real visitors for Google to show real-user ("field") data. The numbers above are lab results from one test run. Scores can move a few points between runs.
- On all three sites, the biggest problem is LCP: the time until the main image or heading appears. Both WordPress sites take around 8 seconds to show it, against 3.6 s on the new platform.
- Meditrina's report also flagged about 5.3 MB of page weight, about 500 KB of unused JavaScript, and 1.5 s of render-blocking files.
- Neither WordPress robots.txt blocks Google or AI crawlers. The Urban Laundry site has no robots.txt. That isn't harmful, but it should have one that points to a sitemap before launch.
- Meditrina's Agentic Browsing check had two failures: "Accessibility tree is not well-formed" and "ARD manifest is invalid".

## Note to the Meditrina owner

> Hi,
>
> I tested meditrina.com.au with Google's free speed checker, which loads the site like an average phone on a slow connection. It scored 70 out of 100. The main image took about 8 seconds to appear. A site we built on our newer platform scored 90 and showed its main content in under 4.
>
> This matters because Google ranks pages higher when they load quickly on phones, and many visitors leave before a slow page finishes. AI tools like ChatGPT also read websites to answer questions. The same test found two problems that make your site harder for them to read. Our new site had none.
>
> The good news is that nothing on your site blocks Google or AI tools.
>
> Moving platforms would make your pages much lighter and faster on phones, and let us describe your business in a format Google and AI tools read directly.

## Corner Laundry page – AI-ready changes

- **Title** (52 characters): `Corner Laundry | Same-Day Wash & Fold in Surry Hills`
- **Meta description** (143 characters): `Friendly Surry Hills laundromat with self-service machines, same-day wash and fold, ironing and doona cleaning. Open 7 days. Call 02 5550 1234.`
- **Structured data:** `LocalBusiness` JSON-LD with address, phone, email and opening hours. validator.schema.org showed **0 errors, 0 warnings**.
- **Photo:** shopfront.jpg was ___ KB at ___ × ___ px. shopfront.webp is ___ KB at ___ × ___ px. `width` and `height` are set on the `<img>`.
