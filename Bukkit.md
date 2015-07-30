## Bukkit Installation

> Currently the java src is compiled old-school style, ie... no `pom.xml`  So therefore to compile the source you will have to download the proper server.jar file according to which build you wish to compile and then reference it via your IDE.

1. Make sure you're using the proper Minecraft version for your build.
1. Download the WooMinecraft.jar File (Coming Soon)
1. Upload .jar file into your Minecraft server in the plugins directory.
1. Restart/start your server.

## Bukkit Permissions

Node Name  | Description
---------- | -----------
`woo.*`  | Allows all current and future permissions
`woo.admin` | Allows key generation/change (Admin only)

### Commands
* `/woo register` - Generates or displays current key from config file, see below.
* `/woo reload` - Reloads current configuration. _(may be broken at the moment)_
* `/woo check` - Checks for Recent Purchases.

## Bukkit Config

```
WooMinecraft:
  web:
    time_delay: 1500
    url: http://agedcraft.net/
    key: tph164*************euilngf
```

### Config Options
* **key:** Randomly generated when you run /woo register.  This is used in the WordPress installation.
* **url:** A URL to your WordPress installation.
* **time_delay:** The amount of seconds between web checks, 1500 is recommended.