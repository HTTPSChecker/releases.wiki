
When adding a site we will supply you with both the report uri and example headers you can use on your site. 

If for example you're using a hosted application, they may offer a security setting where you can set a CSP header. 

Or for a custom PHP app for example, you would want to add the header we provide (under the other examples > PHP) on a file included by all other PHP files inside your app. Or use the .htaccess option if using an Apache web server.

On Wordpress if you have access to the .htaccess file you can add the header we supply when setting up a site. But an alternative way to add this in is with a Wordpress plugin:
https://wordpress.org/plugins/wp-content-security-policy/

Another way for Wordpress, I've found this article for adding custom HTTP headers into Wordpress pretty useful:
https://www.gracefulsecurity.com/adding-http-security-headers-to-wordpress/
In this example they are setting a "strict-transport-security" header but you could replace this with "content-security-policy-report-only" and the value as the rest of the header provided on our site. 
