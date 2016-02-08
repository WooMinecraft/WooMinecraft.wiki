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
lang: en

update_interval: 1500

url: http://playground.dev

key: ''
```

``` The Key will usually have 32 characters if not all the time :) ```
### Config Options
* **Lang:** Set this to the desired language file you wish to load. See below where you can find the language files 
* **key:** Randomly generated when you run /woo register.  This is used in the WordPress installation. Don't give this key to anyone and don't change it by yourself!
* **url:** A URL to your WordPress installation. If you installed WordPress in a subdirectory, it should point there.
* **time_delay:** The amount of seconds between web checks, 1500 is recommended.

Language Files can be downloaded here: **[https://github.com/WooMinecraft/WooMinecraft-Languages/tree/master/Languages](https://github.com/WooMinecraft/WooMinecraft-Languages/tree/master/Languages)** 

##[Next: Setting up the WordPress side](https://github.com/WooMinecraft/WooMinecraft/wiki/Step-2:-Setting-up-the-wordpress-side)