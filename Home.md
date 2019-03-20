Welcome to the WooMinecraft wiki!

## Donations
Donations are always appreciated and tell me that someone actually cares.
_https://www.paypal.me/JayWood_

## Create The Store
* [Step 1: Server Plugin Installation & Configuration](https://github.com/WooMinecraft/WooMinecraft/wiki/Step-1:-Server-Plugin-Installation)
* [Step 2: WordPress Side Installation](https://github.com/WooMinecraft/WooMinecraft/wiki/Step-2:-Setting-up-the-wordpress-side)
* [Step 3: Create a new package](https://github.com/WooMinecraft/WooMinecraft/wiki/Step-3:-Creating-A-Package) 

## Downloads
* Server Plugin ([Stable](https://github.com/WooMinecraft/WooMinecraft/releases/latest)|[All](https://github.com/WooMinecraft/WooMinecraft/releases))
* WordPress Plugin ([Stable](https://github.com/WooMinecraft/woominecraft-wp/releases/latest)|[All](https://github.com/WooMinecraft/woominecraft-wp/releases))

## Translation Guidelines
* [Translating WooMinecraft](https://github.com/WooMinecraft/WooMinecraft/wiki/Translating-WooMinecraft)

## Support
* [Issue Tracker](https://github.com/WooMinecraft/WooMinecraft/issues)

## Contribute
* [Contribution Guidelines](https://github.com/WooMinecraft/WooMinecraft/blob/master/CONTRIBUTING.md)
* [Contributor List](https://github.com/WooMinecraft/WooMinecraft/graphs/contributors)

## Package Organization Guide
* [Click here](https://github.com/WooMinecraft/WooMinecraft/wiki/Organization)

## FAQs

### Free web hosting
Generally free web hosts do not allow for direct JSON or API feeds - for which WooMinecraft depends on to communicate between WooCommerce and your server.

### org.json.JSONException: A JSONObject text must begin with '{' at 1 [character 2 line 1]
This isn't common, but it has popped up on a few installs, so here's a few points to consider.

* Set `debug: true` in your config, and provide the log in your ticket.
* Ensure the URL in your config is set to the WordPress site url.
* Make sure the URL you're using has **zero redirects**, _ie_ from a non `www` domain like `http://example.com` to a `www.example.com` domain.
* Review your config, make sure it has [all the settings](https://github.com/WooMinecraft/WooMinecraft/wiki/Step-1:-Server-Plugin-Installation#plugin-config)
* If you're still getting this error consider setting the URL to your shop url, something like `http://example.com/shop`
* If you are using Cloudflare follow Cloudflares documentation [here](https://support.cloudflare.com/hc/en-us/articles/200170006-Do-I-need-to-whitelist-my-server-IPs-)
### Getting Support

> OMFG This sucks, I need help now... fix your @$@#$@$

I hear you, and I sympathize, understand that this project is fully open source and built of my own free will. I am a Husband and Father of 3 with a full time job as a web-developer. Support for this project is typically limited to the weekends.

If you would like to support this project financially, the link is above. Reviews are always welcome on the [spigot resource page](https://www.spigotmc.org/resources/woominecraft-donation-plugin.25517/). Supporting this project, even if it's just a review, lets me know people are interested and gives me the drive to do more. After all, without support, we as developers, will never grow.

### Do you support cracked accounts?
Nope, I will **NEVER** support unpaid accounts.