**All requests, responses, and messages shall be transmitted as raw JSON.**

# `POST /api/search`
Search the server's music library. Cadence is additionally aware of audio file metadata for album, year, and genre, meaning you may also try to search by any of those parameters. This API call returns a list of results ordered by relevance.

**Request**
```
{ "search": "railgun" }
```
**Responses**
```
    200 OK [ { "ID": "1", "Artist": "fripSide", "Title": "only my railgun", "Album": "only my railgun - Single", "Genre": "J-Pop", "Year": 2009}, ...]
    400 Bad Request
```

# `POST /api/request/id`
Submit a request for a specific song to be played. This call accepts a song ID, which is an impermanent label Cadence applies to each song and is not an inherent attribute of the song file itself. Therefore, you should execute a search for an ID as a prerequisite to request if you want a guaranteed result. Also consider using /api/request/bestmatch to request the number one search result automatically.

**Request**
```
{ "ID": "1" }
```
**Response**
```
    202 Accepted
    400 Bad Request
    429 Too Many Requests - This indicates you have made too many song requests within the timeframe configured for Cadence's request rate limiter.
```


# `POST /api/request/bestmatch`
This call executes a search, selects the number one result (the most relevant result to the search), and submits a request for it. This is Cadence's equivalent to Google's "I'm Feeling Lucky".

**Request**
```
{ "Search": "only my railgun fripSide" }
```
**Response**
```
    202 Accepted
    400 Bad Request
    429 Too Many Requests - This indicates you have made too many song requests within the timeframe configured for Cadence's request rate limiter.
```

# `GET /api/nowplaying/metadata`

Gets all text metadata on the currently playing song. If there are multiple audio files on the server which share the exact same title and artist, Cadence will return the first result only.

Does not return album art. To get album art, use `/api/nowplaying/albumart`.

**Response**
```
    200 OK { "ID": "1", "Artist": "fripSide", "Title": "only my railgun", "Album": "only my railgun - Single", "Genre": "J-Pop", "Year": 2009}
    404 Not Found - This indicates the song currently playing is not in Cadence's internal database.
```

# `GET /api/nowplaying/albumart`
Gets the base64-encoded album art of the currently playing song.


**Response**
```
    200 OK { "Picture": "(base64 encoding of album art)" }
    404 Not Found - This indicates the song currently playing did not get written to Cadence's internal database or more likely simply does not have any artwork metadata.
```

# `GET /api/listeners`
Returns the number of connected listeners.

**Response**
```
    200 OK { "Listeners": 14 } 
```

# `GET /api/listenurl`
Returns the direct audio listen URL. This is used for programmatically setting any audio sources.

**Response**
```
    200 OK { "ListenURL": "cadenceradio.com/cadence1" }
```

# `GET /api/version`
Returns the server version.

**Response**
```
    200 OK { "Version": "5.0.0" }
```

# `GET /api/radiodata/sse`
This is a special server-sent event (SSE) connection API.

Clients may connect to this endpoint, and as long as they stay connected, will receive server-pushed data as it changes live on the backend without the need for the client to poll. The data is sent within one second after a change is observed.

All data transfer happens through only one event source and is differentiated by unique events. At the moment, this event source will monitor and notify changes for title, artist, listenurl, and listeners. All of these can also be fetched on-demand through their respective API endpoints.

As an example, if the playing song changes, all connected clients receive a "title" and "artist" event from the server. Here is an example of subscribing to the event stream in JavaScript:

```
let eventSource = new EventSource("/api/radiodata/sse");
eventSource.addEventListener("title", function(event) {
    console.log(event.data);    // "only my railgun"
});
eventSource.addEventListener("artist", function(event) {
    console.log(event.data);    // "fripSide"
});
eventSource.addEventListener("listenurl", function(event) {
    console.log(event.data);    // "cadenceradio.com/cadence1"
});
eventSource.addEventListener("listeners", function(event) {
    console.log(event.data);    // 14
});
```
