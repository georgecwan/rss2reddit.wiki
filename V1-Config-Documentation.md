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

The first section of the YAML file stores the credentials needed for the program to connect to the Reddit API and have the necessary permissions to post on your account.

### Fields:
- **`user`**: The username of the Reddit account.
- **`password`**: The password of the Reddit account.
- **`client_id`**: The client ID of the registered Reddit application.
- **`client_secret`**: The client secret of the registered Reddit application.

## Subreddits