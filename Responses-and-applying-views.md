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