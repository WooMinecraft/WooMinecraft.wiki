## Installation

1. Make sure you're using the proper Minecraft version for your build.
1. Download the [WooMinecraft.jar File](https://github.com/WooMinecraft/WooMinecraft/releases/latest)
1. Upload .jar file into your Minecraft server in the plugins directory.
1. Restart/start your server.
1. Use /woo register to generate the key

## Permissions

Node Name  | Description
---------- | -----------
`woo.*`  | Allows all current and future permissions
`woo.admin` | Allows key generation/change (Admin only)

### Commands
* `/woo check` - Checks the server for pending deliveries.

## Quickstart

>For those who don't want to read everything.

1. Upload plugin to Minecraft Server
1. Start server so the default config is generated.
1. Shutdown server
1. Edit the `key` and `url` config options to match your setup ( see below for explanation )
1. Start Server

## Plugin Config

**Ensure any strings such as the URL or lang setting are encased in quotes, on some servers this is required, but there's no way of telling.**

```
# Set this to the desired language file you wish to load.
#
# If your l10n is not available but one is that you know how to speak,consider
# contributing to this plugin at https://github.com/WooMinecraft/WooMinecraft/
lang: "en"

# This is how often, in seconds, the server will contact your WordPress installation
# to see if there are donations that need made.
update_interval: 1500

# You must set this to your WordPress site URL.  If you installed WordPress in a
# subdirectory, it should point there.
url: "http://playground.dev"

# This must match the WordPress key in your admin panel for WooMinecraft
# For security purposes, you MUST NOT leave this empty.
key: ""

# Set to true in order to toggle debug information
debug: false
```

### Explanation
* **Lang:** Set this to the desired language file you wish to load. See below the list of available languages. 
* **Key:** Randomly generated when you run /woo register.  This is used in the WordPress installation. Don't give this key to anyone and don't change it by yourself! The Key will usually have 32 characters if not all the time :)
* **Url:** A URL to your WordPress installation. If you installed WordPress in a subdirectory, it should point there.
* **Time_delay:** The amount of seconds between web checks, 1500 is recommended.

You can select a language from this list:
* **en** (English)
* **nl** (Dutch/Nederlands)
* **es** (Spanish/Español)
* **de** (German/Deutsch)

##[Next: Setting up the WordPress side](https://github.com/WooMinecraft/WooMinecraft/wiki/Step-2:-Setting-up-the-wordpress-side)