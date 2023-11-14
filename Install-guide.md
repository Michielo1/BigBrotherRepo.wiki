# Install guide

Here you can find an install guide for the BigBrother plugin.

There is a lot of content on this page but don't get overwhelmed just quite yet! This page is structured in:
* How to configure all the Modules
* How to configure the discord webhook
* How to configure the commands

In the sidebar you can find the shortcuts to any specific section. If you need help you can always contact support [here](https://discord.gg/XkDPdEfcQJ).

**NOTE: This wiki has been made for version 1.3.x! If you have a lower version, UPDATE. If you have a higher version, this guide may be dated.**

***

## Install latest version

You can find the latest version of BigBrother on [spigot](https://www.spigotmc.org/resources/bigbrother-free-ai-chatfilter-anti-vpn-anti-alt-extra-security.112372/) and in this github repository [here](https://github.com/Michielo1/BigBrotherRepo/releases). After having downloaded the jar file, you can upload this in your plugins folder and restart your server. After having done this, a BigBrother folder will have been created in your plugins folder. Let's continue to set it up!

**NOTE** if you have any punishments set to `mute` or `ban` you need a supported punishment plugins!

Supported punishment plugins:
* [Litebans](https://www.spigotmc.org/resources/litebans.3715/)
* [AdvancedBans](https://www.spigotmc.org/resources/advancedban.8695/)

If BigBrother refuses to use any of the above plugins, please check out the [advanced configuration](https://github.com/Michielo1/BigBrotherRepo/wiki/Advanced-Configuration) where you can force BigBrother to use any of the plugins stated above.

***

## API Configuration

Before we start with the Module Configuration and fully configure what the plugin does and how it works, we need to set up the API used by BigBrother. 

In the config.yml file the API configuration section will look similar to this:
```
# Here you can set up what API will be used!
API:
  # Modes: ["Kauri", "Proxycheck"]
  mode: "Kauri"
  license:
    # For kauri this is optional, in that case there are a free 20k queries a month
    # Exceeding the monthly/daily limit can cause errors and means BigBrother is unable to keep anti-vpn functionality working
    key: ""
```

we support [KauriVPN](https://funkemunky.cc/shop) and [Proxycheck](https://proxycheck.io/). KauriVPN supports up to 20.000 queries a month for free, so if you do not have that active of a server you may not even have to change the mode. If you need over 20.000 queries a month or want to use proxycheck, you need to set the `mode` setting to the service you would like to use and the `license key` value to your API key.

The API will get used for:
- VPN detection (Fully)
- Suspicious permission detection (Extra)
- Alt detection (Extra)

Note that where it says 'Extra', the module or mode will still work but with degraded accuracy.

## Module Configuration

The config.yml file contains the basic configuration for BigBrother. You will be able to find the different modules, a discord webhook and commands in here. If you are looking to also set up the bungee-hook to ensure alerts are broadcasted over the entire network, please see <SOON>.

### ChatControl
Let's first set up chatcontrol which is in the Modules part of the configuration. It will look similar to this:
```
  chatcontrol:
    enabled: true
    # Modes: ["Machine Learning", "Hardcoded"]
    mode: "Machine Learning"
    discord_alert: true
    punishment:
      enabled: true
      # Modes: ["kick", "mute", "ban", "delete"]
      mode: "Delete"
      # Durations are only applicable for the kick, mute and ban mode
      duration: 10m
```

First of all we need to decide if we want chatcontrol to be enabled or disabled, we can do this by changing the value of `enabled` to true or false. 

After that we can choose the module `mode`, BigBrother supports both hardcoded chatcontrol and machine learning chatcontrol. Machine learning works with datasets which you can modify or replace. The dataset **ChatModel.csv** will have been generated in `plugins/BigBrother/chatcontrol`. Hardcoded works with a regex system using a list of blocked words. The hardcoded mode will generate **blocked-words.yml** in `plugins/BigBrother/chatcontrol`. 

Please note the standard **ChatModel.csv** was made for English and may falsely flag messages as insults! 
In this repository you can find the latest **ChatModel.csv** [Here](https://github.com/Michielo1/BigBrotherRepo/blob/master/resources/chatcontrol/ChatModel.csv). (**NOTE: Since 1.2.0 the newest ChatModel.csv will get downloaded at plugin startup!**)

After that there are a number of other configuration options that we can change. the `discord_alert` value decides if a discord log message will be sent through the discord webhook. The `punishment` options are if a player gets caught insulting or swearing and are pretty self-explanatory.


### Alt-detection

Next is the alt-detection configuration. This will look similar to this:
```
  alt-detection:
    enabled: true
    # Modes: ["IP", "Location"]
    mode: "Location"
    discord_alert: true
    # The punishment will only go in effect when an alt is currently online
    # This does not prevent the player from having an alt online at a different time
    punishment:
      enabled: true
      # Modes: ["kick", "ban"]
      mode: "kick"
      # Durations are only applicable for the mute and ban mode
      duration: 10m
      # How many alts are allowed to be online before the player joining will get punished
      amount_of_alts: 2
```

Many of the same options with the same meanings as in the ChatControl configuration are available such as `enabled`, `discord_alert` and the `punishment` options. Note that for the `mode` option we currently only support *'IP'* so make sure to leave that unchanged. The `amount_of_alts` decides how many detected alts can be online at any given moment, if this is exceeded a new login attempt will be stopped but the players already online won't notice anything.


### Anti-vpn

Next up is the anti-vpn configuration. 
```
  # Please note that this will only work if the API works!
  anti-vpn:
    enabled: true
    discord_alert: true
    punishment:
      enabled: true
      # Modes: ["Kick", "ban"]
      mode: "kick"
      # Durations are only applicable for the mute and ban mode
      duration: 10m
```
For the options `enabled`, `discord_alert` and the `punishment` options you may need to take a look at the ChatControl part of this guide as these have the same meaning and will not be discussed again. 


### Suspicious Behavior

The last module currently available is the suspicious behavior module. This will look similar to:
```
  suspicious_behavior:
    permission:
      enabled: true
      discord_alert: true
    rogue:
      enabled: true
      discord_alert: true
```
This module is split up in the `permission` and `rogue` sections. These sections will blacklists an IP that BigBrother deems suspicious. The permission mode will detect suspicious login attempts into an account with OP or the '*' permission. If your server is in `online-mode` you can probably **disable** this module. This is mostly an extra safety buffer for servers that have `online-mode` to `false`. The rogue mode triggers when a staff member (including with OP or with the '*' permission) rapidly bans, kicks, kills, mutes and/or gives players OP. If multiple of these events happen after each other, the player doing it will be blacklisted. This can give an added layer of security for servers but can also mean a legitimate staffmember might be blacklisted by accident.

***

## Webhook configuration

BigBrother has advanced discord logging. In the config.yml the configuration for this will look similar to:
```
# Here you can setup a discord webhook to alert you!
Discord_hook:
  url: ""
```
To create a webhook URL please follow [this](https://support.discord.com/hc/en-us/articles/228383668-Intro-to-Webhooks#:~:text=Once%20you%27ve%20selected%20the%20repo%2C%20go%20into%20the,the%20end%20of%20it.%20Yes%2C%20like%20five-reallys%20important.) article from discord. After having made the discord webhook, you can simply paste the URL into the config.yml url.

Please note that the config.yml has multiple modules that include a `discord_alert` value, we will only send a discord log when one of these modules is triggered and the `discord_alert` is set to `true`.

***

## Commands Configuration 

(COMING SOON)