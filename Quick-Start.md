This documentation focuses on the mobile module (com.instagram4j.mobile). The web module shares ~99% of the design and the same examples below can be used as a guide for the web variant (package com.instagram4j.web) with minor API differences (session/csrf vs auth token).

Only concise, runnable-style examples for the mobile module are shown. Handle IOException and InstagramException where noted.

Quick notes
- Mobile class: com.instagram4j.mobile.Instagram4j
- Many methods throw InstagramException (and some IOExceptions) — catch or propagate as needed.
- You can create an instance either by logging in (username/password) or by reusing an existing auth token.



## 🚀 Getting Started

### Login with username/password
```java
import com.instagram4j.mobile.instagram4j;
import com.instagram4j.mobile.InstagramException;

try {
    Instagram4j insta = new Instagram4j("USERNAME", "PASSWORD");
    // ready to use!
} catch (IOException | InstagramException e) {
    e.printStackTrace();
}
```

### Reuse an existing auth token
```java
Instagram4j insta = Instagram4j.getInstance(AUTH_TOKEN);
```

💡 **Tip:** Save your `AUTH_TOKEN` and reuse it to avoid logging in every time.



## 👤 Profiles
Fetch and follow someone:
```java
var profile = insta.getProfile("target_username");
profile.follow();
System.out.println("bio: " + profile.bio);
```

Search users:
```java
var results = insta.search("query");
results.forEach(pd -> System.out.println(pd.username + " — " + pd.fullName));
```



## 📰 Feed
Scroll through your feed:
```java
var feed = insta.getFeed(); // FeedPaginator
while (feed.hasNext()) {
    var page = feed.next();
    page.items.forEach(item -> System.out.println(item.id));
}
```



## 📖 Stories
Get stories:
```java
var stories = insta.getStories();
for (var userStories : stories) {
    for (var s : userStories) {
        System.out.println(s.username + " -> " + s.url);
    }
}
```



## 📸 Posting
Upload a picture:
```java
try (InputStream in = new FileInputStream("photo.jpg")) {
    insta.postPicture(in, "Caption text", false); 
    // false = likes/comments enabled
}
```



## 🔗 Posts
Fetch a post by URL:
```java
var post = insta.getPost("https://www.instagram.com/p/SHORTCODE/");
System.out.println(post.caption);
```



## 💬 Direct Messages
Check your inbox:
```java
var inbox = insta.getDirectInbox(10, 5); // maxThreads, maxMessages
System.out.println("total threads: " + inbox.totalThreads);
if (!inbox.threads.isEmpty()) {
    System.out.println("first thread recipient: " + inbox.threads.getFirst().recipient);
}
```



## 📝 Quick Tips
- Save your `AUTH_TOKEN` for faster reuse.
- `postPicture` needs a valid `InputStream` (correct format & size).
- Explore classes like **FeedPaginator**, **Profile**, **Post**, and **Inbox** for more features.

For brief understanding of each Instagram endpoint, you can view the docs for respective class.


