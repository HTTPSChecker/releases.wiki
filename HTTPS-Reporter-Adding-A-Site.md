
Once [signed](./HTTPS-Reporter-Prerequisites) up & subscribed to a [paid plan](https://httpschecker.net/pricing) you can begin adding sites to be monitored. 

Our service works by you adding a Content Security Policy (CSP) header into your site, which browsers read and will report back to us when they find an issue as users load up pages. 

To obtain the header to add to your site, once logged in on our dashboard you'll see a URL input titled "Enter Your Domain:".  
Enter your domain name here, e.g. www.ecommerce.co.uk

This will then present you with the Report URI which can be used inside a CSP header, and, an example header you can use.  
e.g. Content-Security-Policy-Report-Only: default-src https: data: wss: 'unsafe-inline' 'unsafe-eval'; form-action https:; report-uri https://xxxxx.httpschecker.net/report

Under this example header we also offer a range of different coding langauges versions of this to help you add this to your site. 

You will now need to [install this header](./HTTPS-Reporter-Installing-CSP-Header), which we will then confirm is installed correctly if you leave this page open. Or you will need to come back to the dashboard & click confirm at a later stage once the header has been added. 
