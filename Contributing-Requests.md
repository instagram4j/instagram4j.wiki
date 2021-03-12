# Contributing Requests
Instagram may update their requests or add new ones at any time. Thus, requests creation and documentation will be an ongoing issue due to the nature of this library. The library works to emulate request execution found in (ideally the latest) Android Instagram app version. Instagram employs measures to secure against intercepts of its undocumented api by primarily using SSL pinning. Luckily, there are resources to circumvent it.

## Intercepting requests
Please see this guide to install a patched Instagram APK on Android to allow a MITM proxy (Burp Suite) to intercept requests, [here](https://github.com/instagram4j/instagram4j/wiki/Contributing-requests). After, you are ready to document requests and begin contributing!

## Documenting requests
Please be sure to make note of/save endpoints, headers, request and response bodies and in what capacity in the app are they executed. An important note regarding POST requests is that the body "payload" is url encoded instead of the expected JSON payload. This is because Instagram used to sign json payload bodies, but not anymore using SIGNATURE as the signature instead. A typical post url payload will look this:

**URL Encoded (from Burp)**
```
signed_body%3DSIGNATURE.%7B%22_csrftoken%22%3A%22HKkDf9hJyy9qQooP%22%2C%22id%22%3A%22829abb8d-4663-4241-9054-a9349e1eae55%22%2C%22_uid%22%3A%22998689579%22%2C%22_uuid%22%3A%22829abb8d-4663-4241-9054-a9349e1eae55%22%2C%22server_config_retrieval%22%3A%221%22%7D
```

**URL Decoded**
```
signed_body=SIGNATURE.{"_csrftoken":"HKkDf9hJyy9qQooP","id":"829abb8d-4663-4241-9054-a9349e1eae55","_uid":"998689579","_uuid":"829abb8d-4663-4241-9054-a9349e1eae55","server_config_retrieval":"1"}
```

**Actual JSON payload**
```
{
  "_csrftoken":"HKkDf9hJyy9qQooP",
  "id":"829abb8d-4663-4241-9054-a9349e1eae55",
  "_uid":"998689579",
  "_uuid":"829abb8d-4663-4241-9054-a9349e1eae55",
  "server_config_retrieval":"1"
}
```

For contributing requets to this library, you are only concerned with the actual JSON payload. Correctly formatting by appending SIGNATURE and URL encoding is done automatically when sending a request (see IGPostRequest).

## Modeling JSON with jackson Quick Guide

Requests and Responses are JSON objects. Leveraging jackson-databind, conversion between POJOs and JSON is made easy. Here is a basic example response and corresponding POJOs.

**JSON response**
```
{
  "badge_payload":{
    "total_count":3,
    "badge_count_map":{
      "di":1,
      "campaign_notification":2
    }
  },
  "media_ids": [
    "546372776743_32878374938"
  ],
  "status":"ok"
}
```

**Potential POJO**
```java
@Data // Lombok annotation that generates getters for jackson
public class BadgePayloadResponse {
    private BadgePayload badgePayload;
    private List<String> media_ids;
    private String status;

    public static BadgePayload {
        private int total_count;
        private Map<String, Integer> badge_count_map;
    } 
}
```

The field names match those found in the json mapping. We further defined another POJO within called BadgePayload. Though, this can be represented by a Java Map or jackson's JsonNode. jackson is able to convert the json payload to POJO with ObjectMapper. For requests the concept is the same but vice versa. 

## Modeling Request/Response in instagram4j
In instagram4j, we have provided base classes intended to be used for requests and responses. All requests are subclasses of IGRequest which provide abstract methods to define path and query strings. Furthermore, get and post requests are abstracted through IGGetRequest and IGPostRequest. 
### Modeling Get Request and Response Example
Here is an example, modeling a simple get request and corresponding response for Instagram found for most requests.

Observed Get request with query strings
```
GET https://i.instagram.com/api/v1/example/query/?example_query=2&another_query=3
```
 Observed Get JSON Response
 ```json
{
  "status": "ok",
  "num_results": 2,
  "media_ids": [
    "324343253_3438743897",
    "374638909_9937849739"
  ]
}
```
We want to model a new get request using IGGetRequest
```java
@AllArgsConstructor // lombok constructor annotation for convenience
// below we define GteRequest parameterized by the corresponding IGResponse class
// naming follows as: path() + Request
// with the path being example/query/ therefore, ExampleQueryRequest
public class ExampleQueryRequest extends IGGetRequest<ExampleQueryResponse> {
    private int example_query; // fields required
    private int another_query;
    
    // the base url https://i.instagram.com/ is already provided as default
    // you may change the url by override baseApiUrl()
    
    @Override
    public String path() {
        // the path AFTER api/v1/
        // almost all requests are under api/v1/ currently which is the default
        // we have an option to change the apiPath by overriding the default apiPath() method
        return "example/query/";
    }
    
    @Override
    public String getQueryString(IGClient client) {
        // here we override this method to provide query strings
        // we can access injected client here 
        // for convenience IGRequest provides a mapQueryString method
        // example result will be "?example_query=2&another_query=3"
        return mapQueryString("example_query", example_query, "another_query", another_query);
    }

    @Override
    public Class<ExampleQueryResponse> getResponseType() {
        // here we return the Class type of the response
        // this is used for parsing
        return ExampleQueryResponse.class;
    }
    
}
```
Here is the corresponding Response model using IGResponse
```java
@Data // lombok annotation to generate setters and getters
// IGResponse objects are POJOs used to deserialize json
// The naming follows as before: path() + Response
// Though some exceptions are permitted for general responses
// See FeedUsersResponse
public class ExampleQueryResponse extends IGResponse {
    // we are not required to declare status because IGResponse already does so!
    // we are also not required to list all fields; only useful ones should be mapped
    // IGResponse extends IGBaseModel whichs provides a Map fallback for undeclared fields
    private int num_results;
    private List<String> media_ids;
}
```
Now the request can be constructed, executed, and read within Java!
```java
new ExampleQueryRequest(3, 2).execute(client)
.thenAccept(response -> {
    response.getNum_results();
});
```
### Modeling Post Request and Response Advanced Example 
Here is a slightly more advanced example, modeling a simple post request with payload and corresponding response for Instagram found for most requests.

Observed POST request with query strings
```
POST https://i.instagram.com/api/v1/media/post?name=fire&size=2321334
```

Observed POST JSON Payload
```json
{
  "name":"fire",
  "size":2321334,
  "type":"post",
  "use_quick":"negotiate",
  "_csrftoken": "token",
  "device_id": "749837",
  "_uid": "73987983",
  "guid": "839874",
  "phone_id": "8398793"
}
```

Observed JSON response
```json
{
  "status":"ok",
  "media":{
    "id":"726872489374_364873438",
    "user":{
      "pk":246384783493,
      "username":"foobar"
    }
  }
}
```
We want to model a new request using IGPostRequest
```java
@RequiredArgsConstructor // lombok make a constructor that takes all NonNull and/or final fields
@AllArgsConstructor // lombok make a constructor that takes all fields
public class MediaPostRequest extends IGPostRequest<MediaPostResponse> {
    // We use our best judgement to include fields we can change
    // Though we have observed that mostly type and use_quick
    // are the same, this may change in the future, or perhaps
    // there is an obscure use case to change these values
    // so we provide two constructors:
    // new MediaPostRequest(name, size) which will use the defaults
    // new MediaPostRequest(name, size, type, use_quick) which will set all fields
    @NonNull
    private String _name;
    @NonNull
    private Long _size;
    private String _type = "post";
    private String _use_quick = "negotiate";

    @Override
    protected IGBaseModel getPayload(IGClient client) {
        // getPayload returns IGBaseModel
        // in the very rare cases where we do not
        // want the defaults we can specify a non
        // IGPayload instance that is of IGBaseModel
        // in almost every case though IGPayload
        // is used
        return new MediaPostPayload();
    }

    @Override
    public String getQueryString(IGClient client) {
        return mapQueryString("name", _name, "size", _size);
    }

    @Override
    public String path() {
        return "media/post/";
    }

    @Override
    public Class<MediaPostResponse> getResponseType() {
        return MediaPostResponse.class;
    }
    
    // In IGPostRequest, rarely we
    // may want to manually build a request body
    // override the getRequestBody(IGClient client)
    // for this exceptional case
    
    // We define out POJO for the payload here
    // Payload is basically a POJO representing json payload
    // Payloads usually extend IGPayload which will
    // set the defaults applied to almost every post payload
    // we omit the defaults that are already declared in IGPayload
    // such as _csrftoken, device_id, _uid, etc.
    @Data // lombok generate getters and setters for jackson
    private class MediaPostPayload extends IGPayload {
        private String name = _name;
        private Long size = _size;
        private String type = _type;
        private String use_quick = _use_quick;
    }

}
```
We want to model our response using IGResponse
```java
@Data // lombok annotation to generate getters and setters for jackson
public class MediaPostResponse extends IGResponse {
    // We define a POJO to model media JSON object present
    private Media media;
    
    // Though we user inner classes here,
    // some ought to be located in the models
    // package. Picking which to do depends if its a small
    // model only present in this response
    // or if its used (or can be used) elsewhere
    // This case assumes these are specific to one another.
    // Though generally Media and User can be used
    // elsewhere so we ought to put them in the models package
    @Data
    public static class Media extends IGBaseModel {
        private String id;
        private User user;
        
        @Data
        public static class User extends IGBaseModel {
            private long pk;
            private String username;
        }
    }
}
```
However, this would not be fully acceptable. In reality, media json object can actually be modeled by IGMedia model. If your model specific to this request is different, you may define a subclass of IGMedia to reflect those fields. This is to prevent code duplication.
```java
@Data
public class MediaPostResponse extends IGResponse {
    // in reality we find common json models included
    // under the models package
    // please check to see if there is an already existing
    // model and then use it or extend it
    private IGMedia media;
}
```
### Conventions and Standards

 - Requests are meant to model only ONE REST request, not a chain of requests. 
 - Requests are somewhat intended to be immutable and reuseable. However a big exception to this are requests marked IGPaginatedRequest.
 - Not every Request must have a corresponding Response. Some may be effectively modeled by IGResponse.
 - Naming for requests and responses should be similar and follow the basic guideline: path + Request/Response
 - Requests and responses should fall under requests and responses packages
 - Furthermore, they should be under a subpackage where the name is the first level in the path. e.g. MediaPostRequest (path: media/post/) would be in package com.github.instagram4j.instagram4j.requests.media
