This page provides an overview of the configuration options available in the `config.yaml` file. As of v3.0.0, the "Credentials" document has been moved to the `.env` file. For information on the fields within the `.env` file, see the [[V3 Instructions | V3.0.0 Usage Instructions]]. For more information on how the parameters below affect program behaviour, see [[this page | V3 Program Behaviour]]. For help writing YAML files, try the linked resources at the bottom of this page.

## Fields:

- **`name`**: The name of the subreddit (e.g., `mysubreddit1` to refer to `r/mysubreddit1`).
- **`cycles`**: A list of RSS feed configurations for the subreddit. Each subreddit entry can have multiple feed configurations that are checked independently.
  - **`feeds`**: A list of RSS feed details. The program will check one of the feeds until the feed is updated, then move on to the next URL in the list in a round-robin fashion.
    - **`url`**: The URL of an individual RSS feed.
    - **`block`** (optional): A list of blocked words. Items from the RSS feed will not be posted if they contain any of the words in this list. Blocked words are case-insensitive but space-sensitive and punctuation-sensitive.
  - **`check_interval`**: How long (in seconds) the program waits before listening for new content to post.
  - **`flair`** (optional): The flair to apply when posting content from the feeds to the subreddit.

## Example Configuration

Here is an example of a typical `config.yaml`.

```yaml
---
- name: mysubreddit1
  cycles:
    - feeds:
        - url: https://example.com/feed1.rss
          block: [ item1, item2 ]
        - url: https://example.com/feed2.rss
      check_interval: 3600
      flair: Flair
    - feeds:
        - url: https://example.com/feed3.rss
      check_interval: 7200
- name: mysubreddit2
  cycles:
    - feeds:
        - url: https://example.com/feed4.rss
          block: [ ]  # Same as not specifying
        - url: https://example.com/feed5.rss
      check_interval: 14400
```

## Example Breakdown:

For `mysubreddit1`, there are two cycles of RSS feeds:
1. The first cycle contains two feeds: `feed1.rss` and `feed2.rss`. At any one time, the program will be listening to one of the two feeds and attempting to create posts with the flair `"Flair"` for any new content it detects in the feed being listened to. After posting content from one of the feeds, the program waits 3600 seconds (1 hour) before beginning to listen for updates in the other feed.
    - If the title of the update to `feed1.rss` contains the words "item1" or "item2", the content will not be posted and the program will not switch to listening to the next feed.
2. The second feed checks one URL (`feed3.rss`), waiting 7200 seconds (2 hours) after posting before the program begins listening for new content to post. No flair is used when posting.

For `mysubreddit2`, there is one cycle of two RSS feeds (`feed4.rss`, `feed5.rss`). The program waits 14400 seconds (4 hours) after posting from one of the feeds before beginning to listen to the other feed.

## Helpful Links

- [YAML Tutorial: Everything You Need to Get Started in Minutes
](https://www.cloudbees.com/blog/yaml-tutorial-everything-you-need-get-started)
- [YAML Tutorial : A Complete Language Guide with Examples](https://spacelift.io/blog/yaml)