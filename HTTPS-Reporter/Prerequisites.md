
Before getting started with the HTTPS Reporter tool, you need to be sure you're able to install it. 

You will either need access to the code itself, or the ability to install a CSP header through the application or through a plugin.

For example, on Wordpress if you have access to the .htaccess file you can add the header we supply when setting up a site. But an alternative way to add this in is with a Wordpress plugin:
https://wordpress.org/plugins/wp-content-security-policy/

Another way for Wordpress, I've found this article for adding custom HTTP headers into Wordpress pretty useful:
https://www.gracefulsecurity.com/adding-http-security-headers-to-wordpress/
In this example they are setting a "strict-transport-security" header but you could replace this with "content-security-policy-report-only" and the value as the rest of the header provided on our site. 

### Sign up

You can sign up / login with the [link](https://httpschecker.net/login) to the top right of the site.

We currently only offer login via a social network. This means we do not store any passwords, only authorization tokens with those social networks which are regularly refreshed. 

In order to share access to an account you can setup a shared access social account and then sign up to our app with that social account.
