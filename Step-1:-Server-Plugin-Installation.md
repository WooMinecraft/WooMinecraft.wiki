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
* `/woo register` - Generates or displays current key from config file, see below.
* `/woo reload` - Reloads current configuration. _(may be broken at the moment)_
* `/woo check` - Checks for Recent Purchases.

## Plugin Config

**Ensure any strings such as the URL or lang setting are encased in quotes, on some servers this is required, but there's no way of telling.**

```
lang: "en"

update_interval: 1500

url: "http://playground.dev"

key: ""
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