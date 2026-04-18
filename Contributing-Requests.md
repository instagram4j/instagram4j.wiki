# Instagram4j Contribution Guide

Welcome to the **JxInsta** contribution guide! This library is designed to provide a clean, modular interface for interacting with Instagram's private APIs. By following this guide, you can help expand the library by adding new features, routes, and endpoints.

Instagram may update their requests or add new ones at any time. Thus, requests creation and documentation will be an ongoing issue due to the nature of this library. The library works to emulate request execution found in (ideally the latest) Android Instagram app version. Instagram employs measures to secure against intercepts of its undocumented api by primarily using SSL pinning. Luckily, there are resources to circumvent it.

---

## 🏗 Library Architecture & Design

JxInsta follows an **Endpoint-Oriented Design**. Instead of bloating the main class with hundreds of methods, the logic is separated into specific domains.

- **`JxInsta.java` (The Entry Point):** Handles authentication (login) and acts as a gateway to other modules (e.g., `getProfile()`, `getDirectInbox()`).
- **`Endpoints` (The Logic):** Classes located in `com.jxinsta.mobile.endpoints.*` (like `Profile.java`) represent a specific "Route" or "Path".
- **`Utils.java` (The Engine):** A helper class that abstracts `OkHttp` calls. It provides `Utils.get()` and `Utils.post()` methods which automatically handle session tokens and standard headers.
- **`Constants.java` (The Registry):** Stores all URL templates and base configurations.

### Authentication Logic
Login is performed via a `POST` request to the login endpoint. The password is encrypted using the `#PWD_INSTAGRAM_BROWSER` format, which combines a timestamp and the raw password. Upon successful login, the `ig-set-authorization` header is captured as the `token`, which must be passed to every subsequent request.

---

## 🔍 Discovering New Endpoints

To add a feature, you must first "sniff" the communication between the official Instagram client and its servers.

### Mobile Discovery (Primary)
Since `JxInsta` mimics the mobile app, use these tools to find `i.instagram.com` endpoints:
1.  **Tools:** Use [[Charles Proxy](https://www.charlesproxy.com/)](https://www.charlesproxy.com/), [[Proxyman](https://proxyman.io/)](https://proxyman.io/), or [[HTTP Toolkit](https://httptoolkit.com/)](https://httptoolkit.com/).
2.  **SSL Pinning:** You will need a rooted Android device or an emulator with **Frida** to bypass SSL pinning, or use a patched Instagram APK.
3.  **Action:** Perform the action in the app (e.g., "Restrict User").
4.  **Capture:** Look for the request. Note the **URL**, the **HTTP Method** (GET/POST), and the **Request Body** (JSON or Form parameters).

### Web Discovery
For features found on `instagram.com`:
1.  Open Chrome/Firefox Developer Tools (**F12**) and go to the **Network** tab.
2.  Filter by `XHR/Fetch`.
3.  Perform the action on the website and look for requests to `/api/v1/`.

---

## 🛠 How to Contribute

### 1. Adding a New Route (Complete New Path/Class)
If you are adding a category that doesn't exist yet (e.g., `Explore`, `Reels`, or `Settings`):

1.  **Create the Package/Class:** Create a new class in a relevant sub-package:
    `com.jxinsta.mobile.endpoints.explore.Explore`
2.  **Define the Structure:**
    ```java
    public class Explore {
        private final String auth;

        public Explore(String auth) {
            this.auth = auth;
        }

        // Add endpoint methods here
    }
    ```
3.  **Link to Main Interface:** Add a method in `JxInsta.java` to access your new route:
    ```java
    public Explore getExplore() {
        return new Explore(this.token);
    }
    ```

### 2. Adding a New Endpoint (New Method in Existing Class)
If you want to add an action to an existing category (e.g., adding a "Mute" action to the `Profile` class):

1.  **Update Constants:** Add the URL template to `Constants.java`:
    ```java
    public static String friendshipsMute(String pk) {
        return BASE_URL + "friendships/mute/" + pk + "/";
    }
    ```
2.  **Implement the Method:** Add the method in the corresponding class (e.g., `Profile.java`):
    ```java
    public void mute() throws InstagramException {
        // Use Utils.post for actions, Utils.get for fetching data
        Utils.post(Constants.Endpoints.friendshipsMute(this.pk), auth, null);
    }
    ```

---

## 📝 Rules & Best Practices

1.  **Use `Utils` for Networking:** Never initialize your own `OkHttpClient`. Use `Utils.get()` or `Utils.post()` to ensure the `auth` token and User-Agent are correctly applied.
2.  **Error Handling:** Always wrap API calls in a try-catch or throw `InstagramException` so the user knows if the request failed (e.g., "Challenge Required" or "Rate Limited").
3.  **JSON Safety:** When parsing responses, use `res.has("key")` before calling `res.get("key")` to prevent `JSONException` crashes.
4.  **Keep it Fluent:** Design methods to be intuitive. If a method returns a list of items, try to map them to a Data object (like `ProfileData`) rather than returning raw JSON strings.

Thank you for helping make **JxInsta** better!
