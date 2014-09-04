## Android Asynchronous Http Client

**Overview**

An asynchronous, callback-based HTTP client for Android built on top of Apache’s HttpClient libraries. By default, requests are dispatched using a thread (not the app’s UI thread) and callback logic is executed on the same callback thread (using Android's Handler mechanism).

**Choosing version of library**

The library is currently developed in three separate branches, each with it's own specific features:

* [Version 1.4](Version-1.4)
  * Using stock [Android HttpClient](https://developer.android.com/reference/org/apache/http/client/HttpClient.html) (based on **Apache HttpClient 3.X**)
  * Latest **stable** version: **1.4.4**
  * Latest **development** version: **1.4.5**
* [Version 1.5](Version-1.5)
  * Using **Apache HttpClient 4.3.3** [port for Android](hc.apache.org/httpcomponents-client-4.3.x/android-port.html)
  * Latest **development** version: **1.5.0**
* [~~Version 2.0~~](Version-2.0)
  * ~~Using **OkHttp library**, which relies on~~ [~~HttpURLConnection~~](https://developer.android.com/reference/java/net/HttpURLConnection.html)
  * ~~Latest **development** version: **2.0.0**~~

**Reporting Bugs or Feature Requests**

Please report any bugs or feature requests on the github issues page for this project here:  
[https://github.com/loopj/android-async-http/issues](https://github.com/loopj/android-async-http/issues)