This page provides an overview of the configuration options available in the `config.yaml` file. The `config.yaml` file contains two documents, "Subreddits" and "Credentials".

## Table of Contents
- [Subreddits](#subreddits)
- [Credentials](#credentials)
- [Example Configuration](#example-configuration)

## Subreddits

The `subreddits` section allows you to configure multiple subreddits, each with its own set of RSS feeds. The section is composed of a list of subreddits each with the following fields:

```yaml
---
# Subreddits
- name: mysubreddit1
  rss_feeds:
    - urls:
        - https://example.com/feed1.rss
        - https://example.com/feed2.rss
      check_interval: 3600
      flair: Flair
    - urls:
        - https://example.com/feed3.rss
      check_interval: 7200
- name: mysubreddit2
  rss_feeds:
    - urls:
        - https://example.com/feed4.rss
        - https://example.com/feed5.rss
      check_interval: 14400
...
```

### Fields:
- **`name`**: The name of the subreddit (e.g., `mysubreddit1` to refer to `r/mysubreddit1`).
- **`rss_feeds`**: A list of RSS feed configurations for the subreddit. Each subreddit entry can have multiple feed configurations that are checked independently from one another.
  - **`urls`**: A list of URLs of RSS feeds. The script will check one of the feeds until the feed is updated, then move onto the next URL in the list in round robin fashion.
  - **`check_interval`**: The interval (in seconds) at which the feeds should be checked.
  - **`flair`** (optional): The flair to apply when posting content from the feeds to the subreddit.

### Example Breakdown:
For `mysubreddit1`, there are two lists of RSS feeds:
1. The first list checks one of two feeds (`feed1.rss`, `feed2.rss`) every 3600 seconds (1 hour) and applies the flair `"Flair"` when posting content from the feeds. Once an update to one of the feeds is posted, the program moves to checking the other feed.
2. The second feed checks one URL (`feed3.rss`) every 7200 seconds (2 hours). No flair is used when posting.

For `mysubreddit2`, there is one list of two RSS feeds (`feed4.rss`, `feed5.rss`) checked every 14400 seconds (4 hours).

## Credentials

The `credentials` section contains authentication details for accessing the Reddit API.

```yaml
---
# Credentials
user: username
password: password
client_id: client_id
client_secret: client_secret
```

### Fields:
- **`user`**: The username of the Reddit account.
- **`password`**: The password of the Reddit account.
- **`client_id`**: The client ID of the registered Reddit application.
- **`client_secret`**: The client secret of the registered Reddit application.

## Example Configuration

Here is a full example of a typical `config.yaml`.

```yaml
---
# Subreddits
- name: mysubreddit1
  rss_feeds:
    - urls:
        - https://example.com/feed1.rss
        - https://example.com/feed2.rss
      check_interval: 3600
      flair: Flair
    - urls:
        - https://example.com/feed3.rss
      check_interval: 7200
- name: mysubreddit2
  rss_feeds:
    - urls:
        - https://example.com/feed4.rss
        - https://example.com/feed5.rss
      check_interval: 14400
...
---
# Credentials
user: username
password: password
client_id: client_id
client_secret: client_secret
```