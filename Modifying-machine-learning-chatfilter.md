# Modifying machine learning chatfilter

Here you can find out how to modify or create your own dataset that the machine learning chatfilter will use. This page assumes your config.yml has the chatcontrol module **enabled** and the mode set to `Machine learning`. This will generate a folder called chatcontrol which contains a file called `ChatModel.csv`. Note that if, in the advanced_config.yml auto-update is true this will override and changes!

**If anything in this file is vague or too advanced feel free to contact support to walk you through it in easier to understand language!**

## CSV dataset layout (The basics)

The CSV dataset layout is extremely easy. If you open it with a standard text-editor it will look somewhat like this:
```
wtf,0
was that,0
kys,1
```
every line is an entry into the dataset. It contains a certain sentence or word such as `wtf`, a comma which is the seperator, and a classification. 0 stands for an allowed sentence or word while 1 is something that should be punished and removed. Together this makes `wtf,0` a legal word to say and `kys,1` something that will be deleted.

Please note this does mean having a comma in the sentence will give an error. This can be annoying when creating or modifying the dataset but does not have an affect on how sentences are treated as comma's are removed before classifying the text in the code.

## Parsing and error catching
We included multiple features to avoid errors and still start up the plugin correctly with the valid entries while ignoring invalid entries. 

First of all it can be nice to list characters that are removed from the dataset as they can give issues during classification:
"{", "}", "[", "]", "+", "=", "(" and ")" are all removed from sentences, so adding them into your new or modified dataset is **not needed**.

We catch and ignore the entries with the following issues in your dataset:
* Missing a seperator (comma)
* Not having or having an invalid classification (number after seperator)
* Having multiple comma's in an entry
* Having duplicates entries in your dataset

If you rather delete all incorrect entries instead of ignoring them, you can change a value in the `advanced_config.yml` and we will automatically delete incorrect entries instead of ignore them for you. To learn more about this click [here](https://github.com/Michielo1/BigBrotherRepo/wiki/Advanced-Configuration#advanced-machine-learning-chatcontrol-configuration), please keep in mind doing this can be buggy and can incorrectly delete entries, having a backup is highly recommended.

## Using a different file for the dataset

The standard file used for the dataset is ChatModel.csv. If you would like to use a completely different file you can change this in the `advanced_config.yml`. To learn more about this click [here](https://github.com/Michielo1/BigBrotherRepo/wiki/Advanced-Configuration#advanced-machine-learning-chatcontrol-configuration).

## Modifying the classification matching value

How a sentence is classified differs from version to version to hopefully allow a consistent and correct classification. In the `advanced_config.yml` you can change the % of a sentence has to be classified as 'bad'. To learn more about this click [here](https://github.com/Michielo1/BigBrotherRepo/wiki/Advanced-Configuration#advanced-machine-learning-chatcontrol-configuration).