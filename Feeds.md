# Feeds
Feeds are **paginated** which means a request for one only returns a certain amount of objects and a **max_id** (or **cursor** for direct) is needed in future requests for more data. For example, a request for a users followers may return only the first twenty. To retrieve the next amount of followers, you need to pass in **max_id** (which is retrieved from the response of this first request). For convenience, the library provides an iterable and iterator for paginated requests. It is **recommended** to wait in between requests for a reasonable (human) amount of time in order to not trigger a soft ban for spam.

*Example:*
```Java
IGClient client = ...

// using a feed iterable
client.timeline()
.feed().stream()
.limit(2)
.forEach(response -> {
    // do actions with response
    response.getFeed_items().forEach(...);
});
```
*Example:*
```Java
IGClient client = ...
// form a FeedIterator for FeedTimelineRequest
FeedIterator<FeedTimelineResponse> iter = new FeedIterator<>(client, new FeedTimelineRequest());
// setting a limit of 2 responses (initial and one paginated)
int limit = 2;
while (iter.hasNext() && limit-- > 0) {
    FeedTimelineResponse response = iter.next();
    // Actions here
    response.getFeed_items().forEach(...);
    // Recommended to wait in between iterations
}
```