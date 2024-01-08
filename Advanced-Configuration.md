# Advanced Configuration

This page will walk you through all the settings in the advanced_config.yml file. Please note that any changes will only take affect after a restart, as none of the settings in the advanced_config.yml are meant to be changed on the go (as it can lead to errors and even crashes). We highly recommend testing out the plugin after changing something in this file.

**If anything in this file is vague or too advanced feel free to contact support to walk you through it in easier to understand language!**


***


## Advanced Punishment System

BigBrother supports multiple punishment plugins. You can check if one of them got automatically discovered at the following log line which you can find in the console at startup: 
```
[BigBrother] Using punishment system: INTERNAL
```

If the punishment system chosen is `INTERNAL`, no punishment plugin got found. 

This is fine if you do not intend on using any mutes or bans as the internal system handles deletes, kicks and a blacklisting system. This however can become a problem if you intend on using mutes or bans and have, for example, litebans installed on your proxy. In this case BigBrother will not be able to connect to Litebans directly, as it's not on the same server.

We have a workaround for this in the advanced_config.yml. You will be able to find something similar to:
```
# In case you need to change the punishment system
# Note that overriding this value CAN lead to errors
punishment_system_advanced:
  # Manual override. The plugin should be able to detect other punishments plugins unless it's on a bungee server.
  override: false
  # What plugin to use. Note that the ONLY accepted values are documented in the wiki.
  # For this to take effect the override above should be true.
  hardcode: ""
```
We can manually set what plugin we want to be using here, but there is no guarantee this will work as expected. In case you're wondering what actually happens when using this: BigBrother will attempt to dispatch the commands regardless of whether or not they are handled succesfully.

To override the punishment system and set it to a specific plugin, first ensure the `override` is set to `true`. After that the follow values can be used for the `hardcode` setting: `Litebans`, `AdvancedBans` and `Internal`. After a restart the plugin should start up with the log messages indicating the same value as in the advanced_config.yml.


## Advanced Machine Learning Chatcontrol Configuration

Next up is the advanced configuration of the machine learning mode in the chatcontrol module. This will look similar to:
```
# In case u want to further configure the chatcontrol AI module
ml_chatcontrol_advanced:
  file: "ChatModel.csv" # the file used in training
  percentagematch: 5.0 # the % used to flag. the % represents how likely it is to be an insult or can be considered insulting.
  accountForCase: false # If the machine learning algorithm should account for casing
  # Options: ["ignore", "delete"]
  dupe: "ignore"
  # Options: ["ignore", "delete"]
  fault: "ignore"
```
This is relatively straight forward so we will quickly go over the settings:

`file` is what file the model should be using, please note that this file still has to be in the plugins/bigbrother/chatcontrol folder. Also note we currently **only** accept **.csv** files.

`percentagematch` is a bit difficult to explain as the algorithm for handling chatmessages is a bit complicated. Essentially, if the full String is not classified by the model as an insult, we will then take the String apart and classify every word (and depending on your version also a certain subset of the String). If the % of the sentence that is classified as insulting is above `percentagematch`, it actually gets flagged and removed. There is a certain balance to find here as we want to flag if a swear is used, but a sentence might also have one word that gets falsely flagged as it is out of context (it's just the word instead of the sentence). I recommend leaving this at 5% if you use the dataset from the plugin itself as we trained it on 5%, if you are making your own dataset you can - if you'd like - change this value and see how it responds.

`accountForCase` is whether or not the model accounts for case. If this is `false` all characters will be treated the same, both from the dataset and messages. If this is `true` casing _is_ used, which can lead to situations where `fuck` gets flagged but `fUck` doesn't. Once again we recommend leaving this on false if you're using the default datasets as they have been trained with it disabled.

`dupe` and `fault` are both error correctors for the dataset, the dupes are for double entries and fault is for entries with a fault in them. During startup the dataset will get checked and accounted for these possible issues. BigBrother can either ignore them (with the value being `ignore`) or delete these entries (with the value being `delete`). **PLEASE NOTE that having this on delete CAN cause issues and delete more than is necessary, always make a backup before doing this!** That being said it should work fine.

## Ipcheck Advanced Configuration

The ipcheck advanced configuration will look similar to this:
```
ipcheck:
  tag_vpns: true
  # Options: ["full", "cache"]
  tag_vpns_method: "cache"
```
This advanced option decides how to handle the IP's returned in the `/ipcheck` command. If `tag_vpns` is `true` BigBrother will add a "(VPN)" tag after the IP to clearly note the IP as a VPN. 

There are 2 methods to do this, it can either happen from the cache which means it does not require any api requests (with the value being `cache`) or it can happen throught the `full` method in which the IP is checked again using a new api request. **Please note that having this on full can cause A LOT of requests, each IP used will get a new API request**. If a user has been logging in with vpn's that automatically connect and change this can lead to the user having tens of different IP addresses that are linked to the user, which would all get a new API request if  the mode is on full.

## Discord Advanced Configuration

In the discord_webhook configuration you can toggle certain aspects of the Discord log message (note that this does need to be enabled in config.yml first).
```
discord_webhook:
  ip_log: true
  country_log: true
  city_log: true
  isp_log: true
  longtitude_log: true
  latitude_log: true
```
To disable certain aspects, just change `true` to `false`.