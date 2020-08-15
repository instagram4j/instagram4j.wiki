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