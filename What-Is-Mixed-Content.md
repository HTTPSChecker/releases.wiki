
Mixed content is when you have insecure requests / loaded over HTTP, on a page that's loaded securely over HTTPS.  
They become almost little holes in your HTTPS page and can themselves lead to pages being changed even though the page itself is over HTTPS.

There are 2 main types: active mixed content, and passive mixed content. 

Active mixed content is resources such as scripts, iframes, etc. It's when the issue could lead to the page / content being modified and leaving the user vulnerable. Most modern browsers block this, but it will likely lead to scripts that caused this breaking within that page.

Passive mixed content is resources such as images. It's when mainly just the display of pages can be changed, e.g. images loaded over HTTP, it rules out some types of attack, but still leaves the user potentially vulnerable. These will lead to you loosing the secure green lock in the URL bar.

Find out how to [Fix mixed content here](./Fixing-Mixed-Content).
