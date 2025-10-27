# OpenAPI Basic Information

### API Basic Information <a href="#api-basic-information" id="api-basic-information"></a>

* baseurl `https://openapi.xxx.xx`
* All endpoints return either a JSON object or array.
* Data is returned in **Reverse** order. newest first, oldest last.
* All time and timestamp related fields are in milliseconds.



### General Information <a href="#general-information" id="general-information"></a>

* All requests are based on the Https protocol, and the `Content-Type` in the request header information needs to be uniformly set to:`'application/json'`
* For the interface of the `GET` method, the parameters must be sent in the `query string`
* The interface of the `POST` method, the parameters must be sent in the `request body`
* Parameters may be sent in any order.



### LIMITS <a href="#limits" id="limits"></a>

* Access restrictions are based on IP or UID, not API Key.
* The statistics by IP and by UID (account) are independent of each other.
* The total weight of single interface weight according to IP statistics is 12,000 per minute
* The total amount of interface weights by UID is 60,000 per minute
* Each interface will indicate whether the statistics are by IP or by UID, and the weight value of the corresponding request once
* There will be a limited frequency description below each interface.
* A 429 will be returned when either rate limit is violated.



### Endpoint Security Type <a href="#endpoint-security-type" id="endpoint-security-type"></a>

* Each endpoint has a security type that determines the how you will interact with it.
* API-keys are passed into the Rest API via the `X-API` header.
* API-keys and secret-keys **are case sensitive**.



### Signed endpoint security <a href="#signed-trade-yu-userdata-endpoint-security" id="signed-trade-yu-userdata-endpoint-security"></a>

* When calling the **Spot API** interface, the signature parameter should be passed in the `X-SIGN` field in the HTTP header.
* The signature uses the `HMAC SHA256` algorithm. The `API-Secret` corresponding to the API-KEY is used as the `HMAC SHA256` key.
* The request header of `X-SIGN` is based on `timestamp` + `method` + `requestPath` + `body string` (+ means string connection) as the operation object
* The value of `timestamp` is the same as the `X-TS` request header, `method` is the request method, and the letters are all uppercase: `GET/POST`
* `requestPath` is the request interface path For example: `/sapi/v1/order`
* `body` is the string of the request body (post only)
* The signature is not case sensitive.



### Timing Security <a href="#timing-security" id="timing-security"></a>

* The signature interface needs to pass the timestamp in the `X-CH-TS` field in the HTTP header, and its value should be the unix timestamp of the request sending time e.g. `1528394129373`
* An additional parameter, `recvWindow`, may be sent to specify the number of milliseconds after `timestamp` the request is valid for. If `recvWindow` is not sent, **it defaults to 5000**.
* In addition, if the server calculates that the client's timestamp is more than one second ‘in the future’ of the server’s time, it will also reject the request.
* The logic is as follows:

```java
if (timestamp < (serverTime + 1000) && (serverTime - timestamp) <= recvWindow) {
  // process request
} else {
  // reject request
}
```

**Serious trading is about timing.** Networks can be unstable and unreliable, which can lead to requests taking varying amounts of time to reach the servers. With `recvWindow`, you can specify that the request must be processed within a certain number of milliseconds or be rejected by the server.

**It recommended to use a small recvWindow of 5000 or less!**



### Required HTTP Request Header

<table><thead><tr><th width="112.87890625">Header</th><th width="101.75390625">Data Type</th><th>Description</th></tr></thead><tbody><tr><td>X-SIGN</td><td>String</td><td>The request header of <code>X-SIGN</code> is based on <code>timestamp</code> + <code>method</code> + <code>requestPath</code> + <code>body string</code> (+ means string connection) as the operation object.</td></tr><tr><td>X-TS</td><td>String</td><td>Current millisecond-level timestamp.</td></tr><tr><td>X-API</td><td>String</td><td>RWA API Key.</td></tr></tbody></table>



### Signature Example

**body:**

{% code overflow="wrap" %}
```
{"symbol":"RWA/USDT","price":"9300","volume":"1","side":"BUY","type":"LIMIT"}
```
{% endcode %}

**HMAC SHA256 Signature:**

{% code overflow="wrap" %}
```
[linux]$ echo -n "1760520741169POST/sapi/v1/order{\"symbol\":\"RWA/USDT\",\"price\":\"9300\",\"volume\":\"1\",\"side\":\"BUY\",\"type\":\"LIMIT\"}" | openssl dgst -sha256 -hmac "fd5938531f7f6a756d9f26b8a3f40842"

(stdin)= a66f0060b094baebea0808630f95c0f8df07bc0a132921446c29079a7cf8326e
```
{% endcode %}

**Curl command :**

{% code overflow="wrap" %}
```
  (HMAC SHA256)
  [linux]$ curl -H "X-API: 3b5bcdbe490ad969049320137ec9e6eb" -H "X-SIGN: a66f0060b094baebea0808630f95c0f8df07bc0a132921446c29079a7cf8326e" -H "X-TS: 1760520741169" -H "Content-Type:application/json" -X POST 'http://localhost:8081/sapi/v1/order' -d '{"symbol":"RWA/USDT","price":"9300","quantity":"1","side":"BUY","type":"LIMIT"}'
```
{% endcode %}



