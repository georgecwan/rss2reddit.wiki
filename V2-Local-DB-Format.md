#### The information on this page is only for developer use.

For information on configuring and running the RSS2Reddit script, check out the [usage instructions](https://github.com/georgecwan/rss2reddit/wiki/V2.0.0-Usage-Instructions). The `db.json` files are not meant to be directly edited.

## Example db.json

```json
{
  "sub1": {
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
  "sub2": {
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