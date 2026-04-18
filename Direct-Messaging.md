This guide shows how to use **Direct Messages (DMs)** with Instagram4j mobile API (`com.instagram4j.mobile.endpoints.direct`).  
**The web module does not support direct messaging as of now**


### 🔑 Setup
Always start with an auth token:
```java
Instagram4j insta = Instagram4j.getInstance(AUTH_TOKEN);
```

⚠️ Methods may throw `InstagramException` — handle errors properly.

---

### 📥 Fetch Inbox
```java
var inbox = insta.getDirectInbox(10, 5); // maxThreads, maxMessages
System.out.println("total threads: " + inbox.totalThreads);
inbox.threads.forEach(t -> System.out.println("thread id: " + t.id + " recipient: " + t.recipient));
```

### 📂 Read a Thread
```java
String threadId = inbox.threads.get(0).id;
var thread = inbox.getThread(threadId, 20); // fetch messages
var paginator = thread.getMessages();

while (paginator.hasNext()) {
    var page = paginator.next();
    page.forEach(msg -> System.out.println(msg));
}
```


### ✏️ Send a Text
```java
thread.sendMessage("Hello from JxInsta!");
```


### 🖼️ Send an Image
```java
try (InputStream in = new FileInputStream("photo.jpg")) {
    thread.sendImage(in, "Caption for image");
}
```


### 👀 Mark as Seen
```java
thread.markSeen();
```

### 🗑️ Delete / Hide a Thread
```java
thread.delete();
```


### 📬 DM Requests (Pending)
```java
var requests = inbox.getRequests(5, 5);
System.out.println("pending requests: " + requests.size());
```


### 💡 Tips
- **Thread objects** include: `id`, `recipient`, `recipientId`, `displayPicture`, `messages`, `lastItemId`.  
- **MessagePaginator** helps scroll back through older messages.  
- **sendImage** first uploads the picture, then attaches it.  
- **markSeen** requires a valid `lastItemId`.  


✨ With these basics, you can fetch inboxes, read threads, send messages, and manage DMs easily!