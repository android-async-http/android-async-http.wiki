**Introduction**

Version 1.4 is built on top of Android stock version of HttpClient, which is Google's fork of HttpClient 3.x. This means that some advanced functions of the protocol (ex. `HTTP PATCH` or some AUTH methods such as `NTLM` or `SPNEGO`) are unavailable due to limitations of the underlying HttpClient implementation.

**Versions**

Stable, all problems are known: **1.4.4**  
Unstable, with known limitations and fixes from 1.4.4: **1.4.5-SNAPSHOT** (Compiled jar is available from [here](https://oss.sonatype.org/content/repositories/snapshots/com/loopj/android/android-async-http/1.4.5-SNAPSHOT/))

**Tracking issues**  

* Current **1.4.5**: https://github.com/loopj/android-async-http/issues?milestone=2&state=open
* Next **1.4.6**: https://github.com/loopj/android-async-http/issues?milestone=4&state=open

**Features since 1.4.4**

  * Overpassing self-signed SSL certificates with [`MySSLSocketFactory`](https://github.com/loopj/android-async-http/blob/1.4.4/library/src/com/loopj/android/http/MySSLSocketFactory.java) implementation
  * Response Handlers
    * Receiving response to given `File` using [`FileAsyncHttpResponseHandler`](https://github.com/loopj/android-async-http/blob/1.4.4/library/src/com/loopj/android/http/FileAsyncHttpResponseHandler.java)
    * Receiving JSON data, deserialized using Android JSON implementation, [`JsonHttpResponseHandler`](https://github.com/loopj/android-async-http/blob/1.4.4/library/src/com/loopj/android/http/JsonHttpResponseHandler.java)
    * Providing custom JSON deserialization library using [`BaseJsonHttpResponseHandler`](https://github.com/loopj/android-async-http/blob/1.4.4/library/src/com/loopj/android/http/BaseJsonHttpResponseHandler.java)
    * Providing your own variant of `AsyncHttpResponseHandler` by implementing interface [`ResponseHandlerInterface`](https://github.com/loopj/android-async-http/blob/1.4.4/library/src/com/loopj/android/http/ResponseHandlerInterface.java)
    * Receiving binary data (such as images or encrypted blobs) using [`BinaryHttpResponseHandler`](https://github.com/loopj/android-async-http/blob/1.4.4/library/src/com/loopj/android/http/BinaryHttpResponseHandler.java)

**Features since 1.4.5**

  * Response Handlers
    * Receiving progress of upload and download (see [`ResponseHandlerInterface#sendProgressMessage`](https://github.com/loopj/android-async-http/blob/master/library/src/main/java/com/loopj/android/http/ResponseHandlerInterface.java#L38))
    * Processing partially received data using [`DataAsyncHttpResponseHandler`](https://github.com/loopj/android-async-http/blob/master/library/src/main/java/com/loopj/android/http/DataAsyncHttpResponseHandler.java)
  * Preemtive HTTP BASIC authentication (see [`DataAsyncHttpResponseHandler`](https://github.com/loopj/android-async-http/blob/master/library/src/main/java/com/loopj/android/http/DataAsyncHttpResponseHandler.java))
  * Correctly processing 301 and 302 redirects (see [`MyRedirectHandler`](https://github.com/loopj/android-async-http/blob/master/library/src/main/java/com/loopj/android/http/MyRedirectHandler.java))
  * Creating JSON objects and streaming them using provided HttpEntity subclass [`JsonStreamerEntity`](https://github.com/loopj/android-async-http/blob/master/library/src/main/java/com/loopj/android/http/JsonStreamerEntity.java)