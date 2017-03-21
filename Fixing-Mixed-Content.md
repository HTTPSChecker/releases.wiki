
These issues are usually pretty simple to fix. The basis is always to load the content over HTTPS. 

You can do this by either changing the link to point to https:// instead of http://, though this will only work if that resource is available over HTTPS. 

If not available over HTTPS, you could download the resource and host it yourself on your secure HTTPS site.
& if that's not allowed, you'll need to talk to who you get that content from and consider removing it if they refuse to let you host it securely.

### Here's an example fix.
In your page content you might find an image you'd linked to on site.com:  
`<img src="http://site.com/img.png">`

Luckily, site.com have HTTPS, and so to fix the mixed content issue simply change it to:  
`<img src="https://site.com/img.png">`

