# instagram4j
Wiki for instagram4j a wrapper for Instagram's undocumented API in Java

## Quick Usage
**Login:**
```java
IGClient client = IGClient.builder()
        .username("username")
        .password("password")
        .login();
```
**Actions:**
```java
IGClient client = ...

client.actions()
.timeline()
.uploadPhoto(new File("myPhoto.jpg"), "My Caption")
.thenAccept(response -> {
    System.out.println("Successfully uploaded photo!");
})
.join(); // block current thread until complete
```
**Executing requests:**
```java
IGClient client = ...

// Alternatively use client.sendRequest
new FeedTimelineRequest().execute(client)
.thenAccept(response -> {
    response.getFeed_items().forEach(...);
})
.join(); // block current thread until complete
```
# Key concepts
May be moved into Wiki section for detailed documentation.

## IGClient Actions
This library contains currently a very **limited** fluent wrapper for common actions. Such actions usually are composed of multiple requests (e.g. uploading a photo), so for convenience the action is wrapped into a single call. Common requests are also wrapped. This is very **experimental** and subject to design changes at any time.
### *Example:*
Uploading a photo to your timeline using the fluent wrapper
```java
IGClient client = ...

client.actions()
.timeline()
.uploadPhoto(new File("myPhoto.jpg"), "My Caption")
.thenAccept(response -> {
    System.out.println("Successfully uploaded photo!");
})
.join(); // block current thread until complete
```
## IGRequest
IGRequest is the base abstract class for IGPostRequest and IGGetRequest, similar to the previous version. These abstract classes allow for requests to conform to a "standard" for maintainability and readability. The idea is for developers to easily make new requests for new endpoints in the future. IGRequest objects are passed into the **sendRequest** method in IGClient to be executed and parsed into its corresponding response or view. For convenience, IGRequest objects have an **execute** method that takes in IGClient to execute the request. Both methods can send requests asynchronously and both return a **ComletableFuture**. Additionally, **formRequest** in IGRequest objects may be used to form a Request to be executed by OkHttpClient.
### IGPostRequest
For POST actions in the Instagram app, a JSON **payload** is used. The library makes use of jackson-databind to serialize POJO into JSON. In previous versions, the payload had to be "signed". However in newer versions, Instagram does not seem to require that anymore. Some requests do still require a url encoded form with "SIGNATURE" as the signature.
### *Example:*
```java
IGClient client = ...
FeedTimelineRequest request = new FeedTimelineRequest();
client.sendRequest(request)
.thenAccept(repsonse -> {
    // Response
})
.join(); // block current thread until completion
```
```java
IGClient client = ...
FeedTimelineRequest request = new FeedTimelineRequest();
// Alternatively use execute
request.execute(client)
.thenAccept(response -> {
    // Response
})
.join(); // block current thread until completion
```
## IGResponse
POJO for JSON deserialization by jackson-databind. All IGResponse subclasses have a fallback map for properties not explicitly declared. Additionally, a different view entirely can be used to deserialize JSON. The idea is to support newer properties should there ever be updates instead of relying on hard coded properties as previously.
### *Example:*
Extracting story_cta ("See More") link text and then logging it.

Sample JSON for FeedReelsTrayResponse:
```
{
  "tray":[
    {
      "id":"...",
      "story_cta":[
        {
          "links":[
            {
              "webUri":"..."
            }
          ]
        }
      ]
    }
  ]
}
```
Sample code:
```java
IGClient client = ...

client.actions()
.story()
.tray()
.thenAccept(response -> {
    // loops through each user's story (found at the top of the timeline) 
    // if there is a "See More" link then log it
    response.getTray().forEach(tray -> {
        tray.getItems().stream()
        .map(x -> x.get("story_cta"))
        .filter(Objects::nonNull)
        .forEach(story_cta -> {
            ArrayNode node = IGUtils.convertToView(story_cta, ArrayNode.class);
            log.info(node.get(0).get("links").get(0).get("webUri").asText());
        });
    });
})
.join(); // block current thread until completion
```
Alternatively by constructing a POJO and using jackson,
```java
// using lombok for getters
@Getter
public class StoryCta {
    private List<StoryCtaLink> links;
    ...
    public static List<StoryCta> convert(Object o) {
        return IGUtils.convertToView(o, new TypeReference<List<StoryCta>>() {});
    }
    
    @Getter
    public static class StoryCtaLink {
        private String webUri;
        ...
    }
}
```
```java
IGClient client = ...

client.actions()
.story()
.tray()
.thenAccept(response -> {
    // loops through each user's story and if there is a "See More" link, log it
    response.getTray().forEach(tray -> {
         tray.getItems().stream()
        .map(item -> item.get("story_cta"))
        .filter(Objects::nonNull)
        .flatMap(story_cta -> StoryCta.convert(story_cta).stream())
        .forEach(item -> {
           log.debug(item.getLinks().get(0).getWebUri());
        });
    });
})
.join(); // block current thread until completion
```
### Feeds
Feeds are **paginated** which means a request for one only returns a certain amount of objects and a **max_id** (or **cursor** for direct) is needed in future requests for more data. For example, a request for a users followers may return only the first twenty. To retrieve the next amount of followers, you need to pass in **max_id** (which is retrieved from the response of this first request). For convenience, the library provides an iterable and iterator for paginated requests. It is **recommended** to wait in between requests for a reasonable (human) amount of time in order to not trigger a soft ban for spam.
#### *Example:*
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
#### *Example:*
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