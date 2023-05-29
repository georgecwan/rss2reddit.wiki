## Introduction:
The `config.yaml` file is used to store configuration options for this project. This file is in YAML format and contains two sections: `Credentials` and `Subreddits`. You can find a `config.yaml` file to edit in the root directory of the unzipped project folder.

## Format:
```yaml
---
# Credentials
user: my_username
password: my_password
client_id: client_id
client_secret: client_secret
---
# Subreddits
- subreddit_name: subreddit_name1
  rss_url: rss_url1
  delay: delay_in_seconds1
  flair: optional_flair1
- subreddit_name: subreddit_name2
  rss_url: rss_url2
  delay: delay_in_seconds2
```
## Credentials

## Subreddits