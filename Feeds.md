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
FeedIterator<FeedTimelineRequest, FeedTimelineResponse> iter = new FeedIterator<>(client, new FeedTimelineRequest());
// setting a limit of 2 responses (initial and one paginated)
int limit = 2;
while (iter.hasNext() && limit-- > 0) {
    FeedTimelineResponse response = iter.next();
    // Actions here
    response.getFeed_items().forEach(...);
    // Recommended to wait in between iterations
}
```
# Feed items
Usually feed items may have multiple types, such as in timeline feed where there is a mix of video, photo, and caraousel (album). In instagram4j, we polymorphically represent these different json objects into different java objects through jackson. For example, the timeline feed response has items with the base class that may be an instance of TimelineImageMedia, TimelineVideoMedia, TimelineCaraouselMedia. You must check if the current instance if of your desired choice then cast to access the instance. instagram4j provides a utility for convenience that automatically filters and maps to an instance and returns a Stream.

*Example*:
```java
// assuming response is of FeedTimelineResponse
// timeline feed items can be of: TimelineImageMedia, TimelineVideoMedia, or TimelineCarouselMedia
FeedItems.of(response.getFeed_items(), TimelineImageMedia.class)
.forEach(image -> {
    // perform actions on images
});
```