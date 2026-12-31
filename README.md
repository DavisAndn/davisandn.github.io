# davisandn.github.io

Public pages for Backsight: Video Delay Replay, served by GitHub Pages.

- https://davisandn.github.io/ is Backsight's product page (App Store Connect's Marketing URL). It's written for people deciding whether to get the app, and for search engines and AI assistants that quote it: what the app does and who it's for, the facts people compare apps on, and common questions. Its JSON-LD, in the head, names the site for Google (`WebSite`) and repeats the app's name, price and App Store link (`SoftwareApplication`), so change it along with the page. Never add ratings or reviews to it that the App Store doesn't show.
- https://davisandn.github.io/golf/, `/gymnastics/` (gymnastics and cheer), `/dance/` and `/baseball/` (baseball and softball) are sport pages, one for each custom product page planned for the App Store. Each answers what someone in that sport searches for: where to put the phone, which delay to use, and the features that matter there.
- https://davisandn.github.io/backsight/ is the support page (App Store Connect's Support URL). Its address can only change with a new app version.
- https://davisandn.github.io/backsight/privacy/ is the privacy policy (App Store Connect's Privacy Policy URL). When it changes, update the effective date at the top.

Every fact on these pages comes from the App Store listing and the PRD in the app's repository. When the app changes, change the pages with it.

Every page's head has a canonical link, Open Graph and Twitter card tags with the link preview image, and the Smart App Banner (`apple-itunes-app`). `sitemap.xml` lists the pages with the date each last changed, so update a page's date when its content changes, and `robots.txt` points to it. `404.html` is the page GitHub Pages shows for an address that doesn't exist.

`llms.txt` sums up the app and lists the pages in Markdown, for AI assistants that look for one. It repeats the facts, so change it along with the pages.

The file named like `e08d7110….txt` at the root holds the site's [IndexNow](https://www.indexnow.org/documentation) key, which lets the site tell Bing and other IndexNow search engines when pages change. After a change is live, send the changed addresses:

```sh
curl -s -o /dev/null -w '%{http_code}\n' https://api.indexnow.org/indexnow \
  -H 'Content-Type: application/json; charset=utf-8' \
  -d '{"host":"davisandn.github.io","key":"e08d7110f7624b82fb38f250c87fafba","keyLocation":"https://davisandn.github.io/e08d7110f7624b82fb38f250c87fafba.txt","urlList":["https://davisandn.github.io/"]}'
```

A 200 or 202 means it arrived. Google doesn't use IndexNow; it reads `sitemap.xml`.

`google815f8f8c9b229a53.html` proves to Google Search Console who owns the site. Google checks that it's still there, so keep it as it is.

`backsight/images/` holds the captioned App Store screenshots at 600 pixels wide in WebP, `share.jpg`, the 1200 × 630 link preview, and Apple's "Download on the App Store" badge exactly as Apple provides it. Apple's [marketing guidelines](https://developer.apple.com/app-store/marketing/guidelines/) allow one badge per page, at least 40 pixels tall with a quarter of its height clear around it, and ask for the trademark credit line that's in each page's footer.

Plain HTML and CSS, with no build step and no third-party scripts. `.nojekyll` tells GitHub Pages to serve the files as they are.
