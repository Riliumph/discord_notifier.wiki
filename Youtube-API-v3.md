# [Youtube API v3](https://developers.google.com/youtube/data/getting-started?hl=ja)

## [APIのクォータ](https://developers.google.com/youtube/data/determine_quota_cost?hl=ja)

1日10,000 ユニットが与えられ、その中でAPI毎に消費していくらしい。

## APIの種類

### [Activeties.list](https://developers.google.com/youtube/data/reference/rest/v3/activities/list?hl=ja)

### serach.list

> 最新は`search result`？

コストが高い。1回100消費するらしい。

厳密な配信予約取得は以下で行う。

```http
GET https://www.googleapis.com/youtube/v3/search
?part=snippet
&channelId=<CHANNEL_ID>
&eventType=upcoming
&type=video
&key=<API_KEY>
```

### [PlaylistItems.list](https://developers.google.com/youtube/data/reference/rest/v3/playlistItems/list?hl=ja)


### [Videos.list](https://developers.google.com/youtube/data/reference/rest/v3/videos/list?hl=ja)

`search.list`で取得したIDを保持しておけば、ピンポイントで変化を捉えられる。
これはQuotaは1である。
コレを使うことで、配信予約の開始はQuota1で判定できそう。

```http
GET https://www.googleapis.com/youtube/v3/videos
    ?part=liveStreamingDetails,snippet,status
    &id=<VIDEO_ID>
    &key=<API_KEY>
```

```json
{
  "items": [
    {
      "liveStreamingDetails": {
        "scheduledStartTime": "2026-11-18T12:00:00Z"
      }
    }
  ]
}
```

`actualStartTime`が存在しない事が条件。
存在すれば、それは配信中になる。また、`actualEndTime`が存在すれば配信終了を意味する。

### [LiveBroadcasts.list](https://developers.google.com/youtube/data/live/reference/rest/v3/liveBroadcasts/list?hl=ja)

```http
GET https://www.googleapis.com/youtube/v3/liveBroadcasts
    ?part=snippet,status
    &broadcastStatus=upcoming
    &mine=true
```
