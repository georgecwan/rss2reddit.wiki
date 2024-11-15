#### The information on this page is only for developer use.

For information on configuring and running the RSS2Reddit script, check out the [usage instructions](https://github.com/georgecwan/rss2reddit/wiki/V2.0.0-Usage-Instructions). The `db.json` files are not meant to be directly edited.

## Overview
The JSON file stores information about multiple subreddits, where each key at the root level represents a subreddit name. For each subreddit, there are two main components:
- **`update_list`**: A list of objects containing information about the current status of a list of RSS feeds.
- **`rss_sources`**: An object containing metadata about the last time an RSS feed was queried, such as the last modification time, ETag, and the last ID fetched.

## Structure

### Root Level
At the root level, each key corresponds to a specific subreddit. The key is a string representing the name of the subreddit (e.g., `"AskReddit"`, `"worldnews"`, etc.). Each subreddit object stores information about the status of RSS feeds being queried for the subreddit.

```json
{
  "subreddit_name": {...}
}
```

### `subreddit_name` Object
Each `subreddit_name` object contains two main properties:
- **`update_list`**: An array of objects containing update information pertaining to a list of RSS feeds specified in `config.yaml`.
- **`rss_sources`**: An object mapping RSS feed URLs to their metadata.


```json
"subreddit_name": {
  "update_list": [...],
  "rss_sources": {...}
}
```

## Detailed Breakdown

### 1. **`update_list`**
This array holds objects corresponding to a specific list of RSS feeds being queried for a subreddit. Each object in this array contains the following fields:
- **`update_time`** (Integer): The Unix timestamp representing the next time the program will check the RSS feeds.
- **`update_index`** (Integer): The index number of the RSS feed that is being checked next. The index number corresponds to the list of URLs specified in `config.yaml`.
- **`listening`** (Boolean): A flag indicating whether the script will attempt to post the next update to the RSS feed.

Example:

```json
"update_list": [
  {
    "update_time": 1731390957,
    "update_index": 1,
    "listening": false
  }
]
```

### 2. **`rss_sources`**
This is an object where each key is a URL string representing an RSS feed, and the values contain metadata about that feed. The fields are:
- **`last_modified`** (String or null): The last time the feed was modified. The format of this field is determined by the RSS feed. If no modification date is available, this field will be `null`.
- **`etag`** (String or null): The ETag value used for cache validation. If no ETag is available, this field will be `null`.
- **`last_id`** (String): The ID of the most recent item fetched from the feed.

Example:

```json
"rss_sources": {
  "https://example.com/feed1/": {
    "last_modified": "Sun, 10 Nov 2024 18:11:50 GMT",
    "etag": "W/\"f93d52d7dce1a91d68c316584e595676\"",
    "last_id": "10863070"
  },
  "https://example.com/feed2/": {
    "last_modified": null,
    "etag": null,
    "last_id": "1.7106014"
  }
}
```

## Example JSON Structure

Here’s an example of how this structure might look when tracking multiple subreddits:

```json
{
  "AskReddit": {
    "update_list": [
      {
        "update_time": 1731390957,
        "update_index": 1,
        "listening": false
      }
    ],
    "rss_sources": {
      "https://example.com/feed1/": {
        "last_modified": "Sun, 10 Nov 2024 18:11:50 GMT",
        "etag": "W/\"f93d52d7dce1a91d68c316584e595676\"",
        "last_id": "10863070"
      },
      "https://example.com/feed2/": {
        "last_modified": null,
        "etag": null,
        "last_id": "1.7106014"
      }
    }
  },
  "worldnews": {
    "update_list": [
      {
        "update_time": 1730723053,
        "update_index": 0,
        "listening": false
      }
    ],
    "rss_sources": {
      "https://example.com/feed3/": {
        "last_modified": null,
        "etag": null,
        "last_id": "1.7096998"
      }
    }
  }
}
```

## Notes:
- The keys at the root level (e.g. `"AskReddit"`, `"worldnews"`) are dynamic and represent different subreddits.
- Each subreddit can have its own set of updates and RSS feeds.
- The structure inside each subreddit object remains consistent across different subreddits.
