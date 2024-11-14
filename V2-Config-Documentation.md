# Configuration File Documentation

This document provides an overview of the configuration options available in the `config.yaml` file.

## Table of Contents
- [Subreddits](#subreddits)
- [Credentials](#credentials)
- [Example Configuration](#example-configuration)

## Subreddits

The `subreddits` section allows you to configure multiple subreddits, each with its own set of RSS feeds. Each subreddit has the following fields:

```yaml
subreddits:
  - name: "mysubreddit1"
    rss_feeds:
      - urls:
          - "https://example.com/feed1.rss"
          - "https://example.com/feed2.rss"
        check_interval: 60
        flair: "Flair"
      - urls:
          - "https://example.com/feed3.rss"
        check_interval: 120
  - name: "mysubreddit2"
    rss_feeds:
      - urls:
          - "https://example.com/feed4.rss"
          - "https://example.com/feed5.rss"
        check_interval: 180

## Format:
```yaml
---
# Subreddits
- name: mysubreddit1
  rss_feeds:
    - urls:
        - https://example.com/feed1.rss
        - https://example.com/feed2.rss
      check_interval: 60
      flair: Flair
    - urls:
        - https://example.com/feed3.rss
      check_interval: 120
- name: mysubreddit2
  rss_feeds:
    - urls:
        - https://example.com/feed4.rss
        - https://example.com/feed5.rss
      check_interval: 180
...
---
# Credentials
user: username
password: password
client_id: client_id
client_secret: client_secret
```