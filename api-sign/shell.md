# Shell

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
  [linux]$ curl -H "X-CH-APIKEY: 3b5bcdbe490ad969049320137ec9e6eb" -H "X-CH-SIGN: a66f0060b094baebea0808630f95c0f8df07bc0a132921446c29079a7cf8326e" -H "X-CH-TS: 1760520741169" -H "Content-Type:application/json" -X POST 'http://localhost:8081/sapi/v1/order' -d '{"symbol":"RWA/USDT","price":"9300","quantity":"1","side":"BUY","type":"LIMIT"}'
```
{% endcode %}
