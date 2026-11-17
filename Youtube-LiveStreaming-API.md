# [LiveStreaming API](https://developers.google.com/youtube/data/live/getting-started?hl=ja)

## APIの種類

### [LiveBroadcasts.list](https://developers.google.com/youtube/data/live/reference/rest/v3/liveBroadcasts/list?hl=ja)

```http
GET https://www.googleapis.com/youtube/v3/liveBroadcasts
    ?part=snippet,status
    &broadcastStatus=upcoming
    &mine=true
```