## Summary

Each subreddit is associated with cycles of RSS feeds composed of a list of RSS feed URLs. All cycles, even those targeting the same subreddit, are checked and managed independently. For each cycle, the script will go through the RSS feeds within that cycle and "listen" to them one at a time. While "listening", the script will check the RSS feed for new items every 30 minutes. If a new item is found, the script will create a post for the new item in the corresponding subreddit. *(Note: only links added to the RSS feed **after** the script begins listening will be posted. This is to prevent the script from posting old content from RSS feeds on its first startup.)* After posting, the script will wait for some amount of time before beginning to listen to the next feed in the cycle.

For a short outline of the user-configurable options, check out the [[config.yaml documentation | V3 Config Documentation]].

## Table of Contents

- [Blocklist](#blocklist)
- [Discord Webhook](#discord-webhook)

## Blocklist

## Discord Webhook