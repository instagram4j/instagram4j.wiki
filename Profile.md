## 📋 ProfileData — Key Fields
- `username` — handle name  
- `pk` — numeric ID  
- `fullName` / `name`  
- `biography`  
- `profilePicURL`  
- `isPrivate`, `isVerified`, `isBusinessAccount`  
- `posts`, `followers`, `followings` (counts)

---

## 🛠️ Examples
> ⚠️ Many methods throw InstagramException (and sometimes IOException). Always handle errors.

### 1. Fetch a profile
```java
var profile = insta.getProfile("target_username");
System.out.println(profile.username + " (" + profile.pk + ") — " + profile.biography);
```

### 2. Follow / Unfollow
```java
profile.follow();   // follow user
profile.unfollow(); // unfollow user
```

### 3. Get posts (PostPaginator)
```java
var postsPaginator = profile.getPosts();
while (postsPaginator.hasNext()) {
    var page = postsPaginator.next();
    page.forEach(post -> System.out.println(post.id + " — " + post.caption));
}
```

### 4. Followers & Followings (ProfilePaginator)
```java
// Followers
var followersPaginator = profile.getFollowers();
while (followersPaginator.hasNext()) {
    var page = followersPaginator.next();
    page.forEach(p -> System.out.println(p.username + " — " + p.profilePicURL));
}

// Followings
var followingsPaginator = profile.getFollowings();
if (followingsPaginator.hasNext()) {
    var firstPage = followingsPaginator.next();
    // ...
}
```

### 5. Stories & Highlights
```java
var stories = profile.getStory();
stories.forEach(s -> System.out.println("story id: " + s.id + " url: " + s.getUrl()));

var highlights = profile.getHighlights();
highlights.forEach(h -> System.out.println("highlight id: " + h.id));
```

### 6. Typical flow
```java
var profile = insta.getProfile("target_username");
profile.follow();

var postsPaginator = profile.getPosts();
if (postsPaginator.hasNext()) {
    var firstPage = postsPaginator.next();
    firstPage.forEach(p -> System.out.println(p.id + " — " + p.caption));
}
```

---

## 💡 Tips
- Paginators (`PostPaginator`, `ProfilePaginator`) behave like iterators:
  - `hasNext()` → more pages available  
  - `next()` → fetch next page  
- `getStory()` and `getHighlights()` return lists (may be empty).  
- Use `profile.pk` for endpoint-specific requests.  
- Preserve your `AUTH_TOKEN` to avoid logging in repeatedly.

