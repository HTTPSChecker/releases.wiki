
These issues are usually pretty simple to fix. The basis of each fix is always to load the content over HTTPS. 

You can do this by either changing the link to point to HTTPS instead of HTTP, but this will only work if that resource is available over HTTPS. 

If not available over HTTPS, you could download the resource and host it yourself on your secure HTTPS site.

e.g.

Change:
`<img src="http://site.com/img.png">`

To:
`<img src="https://site.com/img.png">`
