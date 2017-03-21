
## Default Options
These are the options available above the "Advanced Options" section.

### URL input
Set the URL of the site you wish to scan:

* www.ecommerce.co.uk
* https://www.ecommerce.co.uk/about/info.html

### CSV of URLs
Available in the [Premium & Enterprise plans](https://httpschecker.net/pricing), you may upload a CSV or text list of URLs to scan instead of our crawler to finding these pages for you. 

### Scan Mode
By default we scan for all mixed content and similar issues. But this option allows you to scan for more specific areas, or even use all / strict mode to scan for insecure `<a>` links, redirects & more. Thisis useful to fine tune your scans at first, but then once initial issues are fixed you can scan in all mode to hammer down all lower priority issues too.

## General

* Crawl HTTPS Origin Only - E.g. if the site you're crawling is available over both HTTP & HTTPS, without a redirect yet set on it, this switch alows you to crawl just the HTTPS version.
* User Agent Switcher - This allows you to emulate a different browser when crawling as by default we tell the web server that it's us / HTTPS Checker crawling them. Some hosts may block bots such as ourselves from crawling sites and so this allows you to try to byepass this.
* Use Robots.txt File Rules - By default we obey robots.txt rules, but on many development / staging sites where you may be working on the HTTPS migration, you may have blocked Google and other bots from crawling it and so you'd need to untick this to allow us to crawl the site.
* Additional Robots.txt Style Rules - Allowing you to add custom robots.txt rules on the fly to filter the crawl.

## Limits 

* Issue Cap - allowing you to stop the scan early to fix issues without building up too many issues in memory.
* Page Cap - allowing you to limit how many pages you want to check.

The following settings allow you to tweak the speed of the scan.

* Queue Interval
* Queue Concurrency
* Crawl Timeout
* Crawl Bail Time

## Proxy 

The proxy settings allow you to see all requests are app makes, as well as allowing you to access sites only available behind a proxy.

* Proxy URL (supports HTTP, HTTPS, Socks proxy & PAC)
* Proxy User (If your site is behind a proxy only allowed to specific user/password access)
* Proxy Pass

## Session

This allows you to crawl a logged in / members area of your site.

* Logged-In Session Crawling


Need futher options? [Contact us](https://httpschecker.net/#contact).
