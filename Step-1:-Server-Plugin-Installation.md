## Installation

1. Make sure you're using the proper Minecraft version for your build.
1. Download the WooMinecraft.jar File (Coming Soon)
1. Upload .jar file into your Minecraft server in the plugins directory.
1. Restart/start your server.
1. Use /woo register to generate the key

## Bukkit Permissions

Node Name  | Description
---------- | -----------
`woo.*`  | Allows all current and future permissions
`woo.admin` | Allows key generation/change (Admin only)

### Commands
* `/woo register` - Generates or displays current key from config file, see below.
* `/woo reload` - Reloads current configuration. _(may be broken at the moment)_
* `/woo check` - Checks for Recent Purchases.

## Plugin Config

```
# Set this to the desired language file you wish to load.
#
# If your l10n is not available but one is that you know how to speak,consider
# contributing to this plugin at https://github.com/WooMinecraft/WooMinecraft/
lang: en

# This is how often, in seconds, the server will contact your WordPress installation
# to see if there are donations that need made.
update_interval: 1500

# You must set this to your WordPress site URL.  If you installed WordPress in a
# subdirectory, it should point there.
url: http://playground.dev

# This must match the WordPress key in your admin panel for WooMinecraft
# For security purposes, you MUST NOT leave this empty.
key: ''
```

``` The Key will usually have 32 characters if not all the time :) ```
### Config Options
* **file:** Woo Minecraft is becoming translatable and so you just put what language file your using :) 
* **key:** Randomly generated when you run /woo register.  This is used in the WordPress installation.
* **url:** A URL to your WordPress installation.
* **time_delay:** The amount of seconds between web checks, 1500 is recommended.

``` Language Files can be downloaded here: **Coming Soon** ```

##[Next: Setting up the WordPress side](https://github.com/WooMinecraft/WooMinecraft/wiki/Step-2:-Setting-up-the-wordpress-side)