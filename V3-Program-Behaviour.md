## Summary

Subreddits are associated with "cycles" each composed of a list of RSS feed URLs. All cycles, even those targeting the same subreddit, are checked and managed independently. For each cycle, the script will go through the RSS feeds within that cycle and "listen" to them one at a time. While "listening", the script will check the RSS feed for new items every 30 minutes. If a new item is found, the script will create a post for the new item in the corresponding subreddit. *(Note: only links added to the RSS feed **after** the script begins listening will be posted. This is to prevent the script from posting old content from RSS feeds on its first startup.)* After posting, the script will wait for some amount of time before beginning to listen to the next feed in the cycle.

For a short outline of the user-configurable options, check out the [[config.yaml documentation | V3 Config Documentation]].

## Table of Contents

- [Title Similarity Checking](#title-similarity-checking)
- [Blocklist](#blocklist)
- [Discord Notifications](#discord-notifications)
- [Logging](#logging)

## Title Similarity Checking

When the script detects a new item in an RSS feed, it will check the most recent posts in the targeted subreddit to scan for titles that are semantically similar to the title of the item being posted. This check is done using spaCy's similarity function, which compares the average word vector between two phrases. For more information on how this works, check out the [official spaCy docs](https://spacy.io/usage/linguistic-features#vectors-similarity). Currently, the program only creates posts with titles that have a similarity score of less than 0.8 with all posts created within the last 6 hours (up to a maximum of 1000 posts). Due to limitations on the accuracy of simple word vector comparisons, many posts will be rejected even if the pre-existing Reddit post has a title that appears unrelated. Currently, there is no way to disable the similarity-checking functionality or customize its threshold for posting.

## Blocklist

Each RSS feed in every cycle can be configured in `config.yaml` with a blocklist unique to the feed, which prevents items that contain certain words or phrases from being posted. Items in the blocklist are space and punctuation-sensitive, but not case-sensitive. Beware of this as short words such as "art" will also cause titles containing words such as "article" to be blocked. Conversely, "art " will prevent this error. However, the program will continue to block titles containing the word "start" while allowing titles where "art" is the last word or is followed immediately by punctuation.

## Discord Notifications

Notifications to a channel within a Discord server can be configured using Discord webhooks. This enables the script to send messages into the Discord channel, but it is unable to read or interact with existing messages within the channel. The script does not have its own name and profile picture, so any notifications sent will use the name and profile picture from the Discord channel settings.

## Logging

The program logs are viewable in two locations: the console of the command line application running the script, and the `.log` file automatically generated within the `db` folder. These logs contain information about the current status of the program as well as past status changes. The `.log` file is more detailed than the console output. Note that the program will overwrite the `.log` file every time it is relaunched, so the file must be moved out of the `db` folder if the user aims to save its contents. Logging is carried out separately from Discord notifications and does not necessarily contain the same information.