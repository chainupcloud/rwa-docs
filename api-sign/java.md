# Java

### Signature Util

```java
import org.apache.commons.codec.binary.Hex;

import javax.crypto.Mac;
import javax.crypto.spec.SecretKeySpec;
import javax.management.RuntimeErrorException;
import java.security.NoSuchAlgorithmException;

public class Signature {
    public static final String HMAC_SHA256 = "HmacSHA256";
    public static Mac MAC;

    static {
        try {
            MAC = Mac.getInstance(HMAC_SHA256);
        } catch (NoSuchAlgorithmException e) {
            throw new RuntimeErrorException(new Error("Can't get Mac's instance."));
        }
    }

    /**
     * 生成sign
     **/
    public static String toSign(String timestamp, String method, String requestPath, String queryString, String body, String secretKey) {

        try {
            // 签名串
            String preHash = preHash(timestamp, method, requestPath, queryString, body);
            byte[] secretKeyBytes = secretKey.getBytes("UTF-8");
            SecretKeySpec secretKeySpec = new SecretKeySpec(secretKeyBytes, "HmacSHA256");
            Mac mac = (Mac) MAC.clone();
            mac.init(secretKeySpec);
            return Hex.encodeHexString(mac.doFinal(preHash.getBytes("UTF-8")));
        } catch (Exception e) {
            throw new RuntimeErrorException(new Error("sign error."));
        }
    }

    private static String preHash(String timestamp, String method, String requestPath, String queryString, String body) {

        StringBuilder preHash = new StringBuilder();
        preHash.append(timestamp);
        preHash.append(method.toUpperCase());
        preHash.append(requestPath);

        if (! queryString.isEmpty()) {
            preHash.append("?").append(queryString);
        }
        if (! body.isEmpty()) {
            preHash.append(body);
        }
        return preHash.toString();
    }

}
```



### Use Example

```java
public class ApiSignTest {
    private static final String apiKey = "3b5bcdbe490ad969049320137ec9e6eb";
    private static final String secret = "fd5938531f7f6a756d9f26b8a3f40842";

    @Test
    public void testNewOrderSign() {
        RequestSignInterceptor.ReqSign reqSign = new RequestSignInterceptor.ReqSign();
        String signTime = System.currentTimeMillis() + "";
        reqSign.setPath("/sapi/v1/order");
        reqSign.setMethod("POST");
//        reqSign.setQueryString("sign1=123&sign2=4567");
        reqSign.setSignTime(signTime);
        reqSign.setBodyString(
                "{\"symbol\":\"RWA/USDT\",\"price\":\"9300\",\"volume\":\"1\",\"side\":\"BUY\"," +
                        "\"type\":\"LIMIT\"}");
        String sign =
                Signature.toSign(reqSign.getSignTime(), reqSign.getMethod(), reqSign.getPath(),
                        reqSign.getQueryString(), reqSign.getBodyString(), secret);
        System.out.println(signTime);
        System.out.println(sign);
    }

}
```



