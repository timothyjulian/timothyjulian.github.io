---
title: "Dynamic rate limiting in Spring Boot with RedBeanLimiter 🫘"
date: 2026-12-01T00:34:00+07:00
draft: false
description: "Follow a catalog request through a Spring quota bean and a Redis counter, then run two copies of the app to see which one rejects the fourth call."
summary: "If Robin has used three requests and I raise the limit to four, how many calls are left? I built RedBeanLimiter to get the same answer from either copy of a Spring Boot app."
slug: "red-bean-limiter"
tags: ["java", "redis", "system design"]
---

## 🌱 Background {#background}

I wanted to change a rate limit while my Spring Boot app was running. Take a reader named Robin who’s allowed three catalog requests in ten seconds. Robin uses all three, then I raise the limit to four. There should be **one** request left. A Spring bean can look up the current allowance on each call, so that’s where I put the rule.

Now put two copies of the catalog behind a load balancer. If each copy keeps its own count, Robin can get six requests through by hitting both. I put the counter in Redis so that both copies agree on how many calls Robin has used.

---

## 🧩 Design {#who-shares-a-quota}

Follow Robin’s `GET /catalog` request. In the demo, the header `X-Demo-Reader: robin` tells the app who’s asking. Before the controller can return any products, Spring routes the method call through the limiter. The limiter asks the catalog’s quota bean which Redis key belongs to Robin and how many calls that key gets in the current window.

{{< mermaid >}}
%%{init: {"flowchart": {"nodeSpacing": 18, "rankSpacing": 26}}}%%
flowchart TD
    accTitle: How one catalog request gets a permit
    accDescr: The Spring proxy intercepts Robin's catalog request. The limiter asks the Spring quota bean for Robin's key, three permits and a ten-second window, then asks Redis to take one permit. Redis counts an admitted call and the catalog returns HTTP 200. If the quota is spent, Redis returns the wait and the HTTP handler sends 429 with Retry-After.
    request["Robin requests /catalog"] --> proxy["Spring proxy calls the limiter"]
    proxy -->|Look up quota| bean["Spring quota bean"]
    bean -->|"Robin's key · 3 calls · 10 s"| acquire["Limiter asks for one permit"]
    acquire --> counter{"Redis counter<br/>below limit?"}
    counter -->|Yes| allowed["Redis counts the call<br/>Catalog returns 200"]
    counter -->|No| blocked["Redis returns time left<br/>Handler sends 429<br/>with Retry-After"]
{{< /mermaid >}}

A *permit* lets the controller method run once. When Redis grants it, Robin gets the product list. When the counter is full, the limiter throws `RateLimitExceededException` before the method runs. The catalog’s HTTP handler sends `429 Too Many Requests` and rounds the remaining wait up to whole seconds for the `Retry-After` header.

---

## ⚙️ Implementation details {#how-redis-decides-who-gets-the-last-call}

The catalog method names the bean to ask. The string `"catalog"` is passed to that bean so it can look up this endpoint’s settings.

```java
@GetMapping("/catalog")
@DynamicRateLimit(sourceContext = "catalog", source = CatalogRateLimitSourceData.class)
public List<String> catalog(@RequestHeader("X-Demo-Reader") String reader) {
    return List.of("Juniper lamp", "Fern bookshelf");
}
```

The part that wraps the method call is a Spring *aspect*. It looks up the bean each time the method is called. These are the four values it reads before contacting Redis. [Rate-limiting aspect](https://github.com/timothyjulian/RedBeanLimiter/blob/v0.1.0/starter/src/main/java/io/github/timothyjulian/redbeanlimiter/autoconfigure/RateLimitAspect.java)

```java
var source = beans.getBean(rule.source());
key = source.getKey(sourceContext);
limit = source.getLimit(sourceContext);
window = source.getWindow(sourceContext);
unit = source.getTimeUnit(sourceContext);
```

In the demo, `getKey` combines the app prefix, `catalog`, and the encoded reader ID. Both copies produce the same key for Robin. A second reader, Sam, gets a different one. The bean also reads `catalog.quota.permits` and `catalog.quota.window` from Spring’s environment, falling back to the values under `redbeanlimiter.policies.catalog`. A service with customer plans could look up the allowance in a database here. The Redis code would work the same way. [Catalog source bean](https://github.com/timothyjulian/RedBeanLimiter/blob/v0.1.0/example/src/main/java/io/github/timothyjulian/redbeanlimiter/example/CatalogRateLimitSourceData.java)

On Robin’s first call, a Lua script creates the Redis counter at one and sets it to expire in ten seconds. On later calls the script checks the count and increments it if there’s room. Running both operations in one script matters when two instances try to take the last permit at the same time. Redis finishes one check and update before starting the other. A rejected call gets back the milliseconds left on the key. [Redis script](https://github.com/timothyjulian/RedBeanLimiter/blob/v0.1.0/starter/src/main/resources/redbeanlimiter/acquire.lua)

That expiration makes this a **fixed window**. A request eight seconds after the first leaves about two seconds on the clock. Changing the permit count takes effect on the next call. Changing the duration takes effect when the next window starts. Robin can use the last two permits just before expiry and another three just after, so a short burst at the boundary is possible.

---

## 🧪 Testing {#try-the-fourth-request}

One running instance would hide the counting mistake I was looking for. To test it, run two copies against the same Redis server and alternate requests between their ports. You’ll need JDK 25, Maven 3.6.3 or newer, and Redis on `127.0.0.1:6379`. If you need a local Redis for the test, leave this running in its own terminal.

```sh
docker run --rm -p 127.0.0.1:6379:6379 redis:7.4-alpine
```

Build the tagged example and run its Redis integration tests.

```sh
git clone --branch v0.1.0 --depth 1 https://github.com/timothyjulian/RedBeanLimiter.git
cd RedBeanLimiter
mvn verify "-Dredbean.test.redis-port=6379"
```

From the repository root, start one catalog per terminal. The port is the only setting that differs between them.

```sh
# First terminal
java -jar example/target/redbeanlimiter-example-0.1.0.jar --server.port=8080
```

```sh
# Second terminal
java -jar example/target/redbeanlimiter-example-0.1.0.jar --server.port=8081
```

Once both have started, send four requests close together with this Bash loop. Keep the reader header the same so that only the destination changes.

```sh
for port in 8080 8081 8080 8081; do
  curl -sS -o /dev/null -w "$port %{http_code}\n" \
    -H 'X-Demo-Reader: robin' "http://127.0.0.1:$port/catalog"
done
```

---

## 📊 Result {#result}

Starting with a fresh counter for Robin, the loop prints the port followed by the HTTP status.

```text
8080 200
8081 200
8080 200
8081 429
```

Look at the last line. The instance on port 8081 has seen Robin only once before this request. It still sends `429` because the two calls on port 8080 used the rest of Robin’s allowance. Change the reader header to `sam` and that same instance can serve the catalog immediately.

What about raising the limit while Robin waits? The catalog integration test does exactly that. It changes the second instance’s allowance from three to four and sends Robin back to that instance. The next call succeeds. The one after it gets `429`. Robin got the **one extra call** I wanted at the start. [Two-instance catalog test](https://github.com/timothyjulian/RedBeanLimiter/blob/v0.1.0/example/src/test/java/io/github/timothyjulian/redbeanlimiter/example/CatalogExampleTest.java)

The release also tested something the loop can’t show. Two Redis clients made 32 calls from a pool of eight threads, racing for seven permits. Seven calls got through and the other 25 got a wait time. That check was one of the 26 tests that passed for v0.1.0. [Concurrency test](https://github.com/timothyjulian/RedBeanLimiter/blob/v0.1.0/starter/src/test/java/io/github/timothyjulian/redbeanlimiter/autoconfigure/RedisFixedWindowTest.java) · [Release test run](https://github.com/timothyjulian/RedBeanLimiter/actions/runs/46473588086)

---

## 🛠️ Use it in your own app {#using-the-starter-in-your-own-app}

If you’re using Spring Boot 4.1.3 on JDK 25, add the v0.1.0 starter to your `pom.xml`. It’s published to GitHub Packages, which requires authentication for Maven downloads. The installation guide has the repository URL and the matching `settings.xml` entry. [Maven installation guide](https://github.com/timothyjulian/RedBeanLimiter/blob/v0.1.0/README.md#install-from-github-packages)

```xml
<dependency>
    <groupId>io.github.timothyjulian</groupId>
    <artifactId>redbeanlimiter-spring-boot-starter</artifactId>
    <version>0.1.0</version>
</dependency>
```

Point each instance at the same Redis server with `spring.data.redis.host` and `spring.data.redis.port`. Then choose where your rule belongs.

- **If the allowance comes from your app**, implement `DynamicRateLimitSourceData` as a Spring `@Component` and name it in `@DynamicRateLimit`, as the catalog does. Use the signed-in user or tenant ID for the key. The demo header makes the example easy to run, but a real caller could change it on every request.
- **If the rule is fixed**, the annotation can hold the numbers. The example’s `/catalog/featured` endpoint uses `@RateLimit(value = "featured", permits = 2, window = "10s")` to share two calls across all readers. A named rule such as `@RateLimit("search")` reads `permits` and `window` from `redbeanlimiter.policies.search` instead. Add `key = "#p0"` to either form when the first argument is a reader ID and each reader needs a separate allowance.

Put either annotation on a public method and call it through an injected Spring bean. A call like `this.catalog(reader)` inside the same bean skips the proxy where the check happens.

There’s one practical difference when Redis is down. With `@DynamicRateLimit`, the limiter logs the Redis failure and lets the catalog serve the request. It does the same for an ordinary exception from the quota bean. An interrupted lookup or an invalid quota, such as a blank key, stops the call. With `@RateLimit`, the Redis error reaches the caller. [Failure behavior in v0.1.0](https://github.com/timothyjulian/RedBeanLimiter/blob/v0.1.0/README.md#how-enforcement-works)

The controller, quota bean, and HTTP handler are all in the runnable example. 🫘 [Browse the v0.1.0 catalog](https://github.com/timothyjulian/RedBeanLimiter/tree/v0.1.0/example)
