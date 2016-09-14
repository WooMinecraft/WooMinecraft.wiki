Welcome to the WooMinecraft wiki!

##Create The Store
* [Step 1: Server Plugin Installation & Configuration](https://github.com/WooMinecraft/WooMinecraft/wiki/Step-1:-Server-Plugin-Installation)
* [Step 2: WordPress Side Installation](https://github.com/WooMinecraft/WooMinecraft/wiki/Step-2:-Setting-up-the-wordpress-side)
* [Step 3: Create a new package](https://github.com/WooMinecraft/WooMinecraft/wiki/Step-3:-Creating-A-Package) 

##Downloads
* Server Plugin ([Stable](https://github.com/WooMinecraft/WooMinecraft/releases/latest)|[All](https://github.com/WooMinecraft/WooMinecraft/releases))
* WordPress Plugin ([Stable](https://github.com/WooMinecraft/woominecraft-wp/releases/latest)|[All](https://github.com/WooMinecraft/woominecraft-wp/releases))

##Translation Guidelines
* [Translating WooMinecraft](https://github.com/WooMinecraft/WooMinecraft/wiki/Translating-WooMinecraft)

##Support
* [Issue Tracker](https://github.com/WooMinecraft/WooMinecraft/issues)

##Contribute
* [Contribution Guidelines](https://github.com/WooMinecraft/WooMinecraft/blob/master/CONTRIBUTING.md)
* [Contributor List](https://github.com/WooMinecraft/WooMinecraft/graphs/contributors)

##Package Organization Guide
* [Click here](https://github.com/WooMinecraft/WooMinecraft/wiki/Organization)

## FAQs

### org.json.JSONException: A JSONObject text must begin with '{' at 1 [character 2 line 1]
This isn't common, but it has popped up on a few installs, so here's a few points to consider.

* Set `debug: true` in your config, and provide the log in your ticket.
* Ensure the URL in your config is set to the WordPress site url.
* Make sure the URL you're using has zero redirects, _ie_ from a non `www` domain like `http://example.com` to a `www.example.com` domain.
* Review your config, make sure it has [all the settings](https://github.com/WooMinecraft/WooMinecraft/wiki/Step-1:-Server-Plugin-Installation#plugin-config)

### Do you support cracked accounts?
Nope, I will **NEVER** support unpaid accounts.