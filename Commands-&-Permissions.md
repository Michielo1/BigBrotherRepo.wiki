# Commands & Permissions 

Here you can find all the commands and permissions that come with the BigBrother plugin.

***

## Commands

Anything wrapped in <> is a needed argument.

* `/clearchat` | Clears the chat for all online players.
* `/altcheck <player>` | Gives you a list of known alts of the player.
* `/ipcheck <player>` | Gives you a list of known IP-addresses of the player.

* `/bigbrother help` | Displays all commands
* `/bigbrother whitelist <IP>` | Whitelists the IP (bypasses suspicious behavior module)
* `/bigbrother blacklist <IP>` | Blacklists the IP (prevents the IP from joining)
* `/bigbrother reload all` | Reloads the configuration and chatmodel
* `/bigbrother reload config` | Reloads the configuration file
* `/bigbrother reload model` | Reloads the machine learning model

## Permissions

### Command permissions
* bb.clearchat | Gives permission to use `/clearchat`
* bb.altcheck | Gives permission to use `/altcheck <player>`
* bb.ipcheck | Gives permission to use `/ipcheck <player>`
* bb.help | Gives permission to use `/bigbrother help`
* bb.admin | Gives permission to use `/bigbrother whitelist <IP>`
* bb.admin | Gives permission to use `/bigbrother blacklist <IP>`
* bb.admin | Gives permission to use `/bigbrother reload all`
* bb.admin | Gives permission to use `/bigbrother reload config`
* bb.admin | Gives permission to use `/bigbrother reload model`

### Admin & Bypass permission (SOON)
* bb.admin | Gives all bypasses
* bb.bypass.chatcontrol | Bypasses chatcontrol checks
* bb.bypass.vpn | Bypasses vpn checks
* bb.bypass.alt | Bypasses alt checks