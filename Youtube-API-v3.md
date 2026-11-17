# [Youtube API v3](https://developers.google.com/youtube/data/getting-started?hl=ja)

## [APIのクォータ](https://developers.google.com/youtube/data/determine_quota_cost?hl=ja)

1日10,000 ユニットが与えられ、その中でAPI毎に消費していくらしい。

## APIの種類

### [Activeties.list](https://developers.google.com/youtube/data/reference/rest/v3/activities/list?hl=ja)

### serach.list

> 最新は`search result`？

コストが高い。1回100消費するらしい。

厳密な配信予約取得は以下で行う。

```
search.list
eventType=upcoming
type=video
channelId=xxx
```

### [PlaylistItems.list](https://developers.google.com/youtube/data/reference/rest/v3/playlistItems/list?hl=ja)


### Video.list

`search.list`で取得したIDを保持しておけば、ピンポイントで変化を捉えられる。
これはQuotaは1である。
コレを使うことで、配信予約の開始はQuota1で判定できそう。

```
videos.list
part=liveStreamingDetails
id=xxx
```