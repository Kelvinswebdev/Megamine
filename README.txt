MEGAMINE SOLUTIONS AFRICA LIMITED — SEO FILES

Files:
- robots.txt: permits normal crawling and points crawlers to the sitemap.
- sitemap.xml: lists the public HTML pages currently visible in the GitHub repository.
- 404.html: a simple custom not-found page (recommended, not required for Search Console).

INSTALLATION:
1. Download and extract this ZIP.
2. Open the Kelvinswebdev/Megamine GitHub repository.
3. Upload robots.txt, sitemap.xml and 404.html into the repository ROOT
   (the same level as index.html and CNAME).
4. Commit the changes to the main branch.
5. Wait for GitHub Pages to deploy.
6. Test:
   https://megaminesolutionafrica.com/robots.txt
   https://megaminesolutionafrica.com/sitemap.xml
   https://megaminesolutionafrica.com/404.html

SEARCH CONSOLE:
After sitemap.xml is publicly accessible, open Search Console > Sitemaps
and submit: sitemap.xml

NOTES:
- The sitemap uses the canonical root domain without www.
- The page list was assembled from the public repository listing. Check that
  every listed HTML page is intended to be public and add any missing public
  pages before submission.
- This package does not contain Google's site-verification TXT record.
  Add that separately in Namecheap DNS if using Domain-property verification.
- robots.txt and sitemap.xml do not replace page-level SEO titles,
  meta descriptions, canonical tags, or structured data.
