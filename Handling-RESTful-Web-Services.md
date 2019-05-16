These days almost every Android app connects to internet to get/send data. You should definitely need to learn how to handle RESTful Web Services as their correct implementation is the core knowledge while creating modern app. This part is going to be complicated. We are going to combine multiple libraries at once to get working result. I am not going to talk about native Android way how to handle internet requests, because in real world nobody use it. Every good app does not try to reinvent the wheel but instead use the most popular third party libraries to solve common problems. It would be too much complicated to recreate the functionality that these well made libraries has to offer.

## What is Retrofit, OkHttp and Gson?
Retrofit is a REST Client for Java and Android. This library in my opinion is the most important one to learn, as it will do the main job. It makes it relatively easy to retrieve and upload JSON (or other structured data) via a REST based webservice. In Retrofit you configure which converter is used for the data serialization. Typically to serialize and deserialize objects to and from JSON you use an open-source Java library – Gson. Also if you need, you can add custom converters to Retrofit to process XML or other protocols. For making HTTP requests Retrofit uses the OkHttp library. OkHttp is a pure HTTP/SPDY client responsible for any low-level network operations, caching, requests and responses manipulation. In contrast, Retrofit is a high-level REST abstraction build on top of OkHttp. Retrofit is strongly coupled with OkHttp and makes intensive use of it.

## Why Retrofit?
* Easy to connect to web-services by translating the API into Java or Kotlin.
* Easy to add Headers and request types.
* Easily Customisable, you can customise it and add say any convertors like Gson, JackSon, Moshi, Prtobuf, XML etc. You can also customise it to add different interceptors and cache.
* It provides additional functionalities such as custom headers, file uploads, downloads, mocking responses (for testing).

## Adding Retrofit into project
```gradle
implementation 'com.squareup.retrofit2:retrofit:2.3.0'
implementation 'com.squareup.retrofit2:converter-gson:2.3.0'
```
