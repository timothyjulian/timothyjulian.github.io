---
title: "Dynamic rate limiting in Spring Boot with RedBeanLimiter 🫘"
date: 2026-12-01T00:34:00+07:00
draft: false
description: "Build a rate limiter around a Spring bean that supplies quotas at runtime, then test how Redis enforces them across two application instances."
summary: "I wanted a Spring bean to decide how many calls a reader gets. Here’s how I built RedBeanLimiter and what happened when two copies of a catalog shared one Redis counter."
slug: "red-bean-limiter"
tags: ["java", "redis", "system design"]
---

## 🌱 Background {#background}

I wanted to build a rate limiter where a **Spring bean could decide the quota on each call**. Say my catalog lets Robin make three requests every ten seconds. If that allowance goes up to four while the app is running, I want Robin to get one more request right away. I also want to reuse the same limiter in a service that looks up a customer’s plan in a database.

Then there’s the second copy of the catalog. If each instance keeps its own counter, Robin can alternate between them and get six requests through. That’s why I put the rule in a Spring bean and the shared counter in Redis. 🫘

---

## 🧩 Design {#who-shares-a-quota}

I used two annotations because the catalog has two different rules.

- **`@RateLimit`** fits the featured shelf. Everyone shares two calls to `/catalog/featured` every ten seconds. The permit count and window can live on the method or in a named configuration entry.
- **`@DynamicRateLimit`** fits the main catalog. Robin and Sam have separate allowances. The annotation names a Spring bean that supplies the Redis key, permit count, window length, and time unit whenever someone calls the method.

Both routes use a fixed window that starts with the first admitted call for a key. If both instances compute the same key for Robin, switching ports spends another permit from the same allowance. Sam gets a separate counter.

---

## ⚙️ Implementation details {#how-redis-decides-who-gets-the-last-call}

Here’s the catalog endpoint. Its only job once a request is admitted is to return the list of products.

```java
@GetMapping("/catalog")
@DynamicRateLimit(sourceContext = "catalog", source = CatalogRateLimitSourceData.class)
public List<String> catalog(@RequestHeader("X-Demo-Reader") String reader) {
    return List.of("Juniper lamp", "Fern bookshelf");
}
```

Before the controller runs, Spring’s proxy calls the rate-limiting aspect. The aspect fetches the bean named in the annotation and passes `"catalog"` to these four methods. [Rate-limiting aspect](https://github.com/timothyjulian/RedBeanLimiter/blob/v0.1.0/starter/src/main/java/io/github/timothyjulian/redbeanlimiter/autoconfigure/RateLimitAspect.java)

```java
var source = beans.getBean(rule.source());
key = source.getKey(sourceContext);
limit = source.getLimit(sourceContext);
window = source.getWindow(sourceContext);
unit = source.getTimeUnit(sourceContext);
```

The catalog source is a `@Component` that implements `DynamicRateLimitSourceData`. It builds the key from the application prefix, the context, and the reader ID in the demo header. Here’s the part that decides how many calls Robin gets.

```java
@Override
public long getLimit(String sourceContext) {
    return quotaProperty(sourceContext, "permits", Long.class);
}
```

For `"catalog"`, that helper reads `catalog.quota.permits` from the Spring environment and falls back to `redbeanlimiter.policies.catalog.permits`. It looks up the window the same way. Reading the allowance on each call means the app can change it while Robin’s counter is still active. [Catalog source bean](https://github.com/timothyjulian/RedBeanLimiter/blob/v0.1.0/example/src/main/java/io/github/timothyjulian/redbeanlimiter/example/CatalogRateLimitSourceData.java)

Redis runs the counter check and update in one Lua script. Robin’s first call creates the key with a ten-second expiration. Each later admission increments it and keeps that expiration. If two instances race for the last permit, only one gets it. For the rejected call, the script returns the milliseconds left on the key. The starter throws `RateLimitExceededException`, and the catalog’s exception handler rounds the wait up to whole seconds for the HTTP `429` response’s `Retry-After` header. [Redis script](https://github.com/timothyjulian/RedBeanLimiter/blob/v0.1.0/starter/src/main/resources/redbeanlimiter/acquire.lua)

A fixed window allows a short burst around its boundary. Robin could spend the last two permits just before the key expires and another three just after. Changing the window length takes effect the next time Redis creates the key.

---

## 🧪 Testing {#try-the-fourth-request}

The fourth request is the interesting one. I wanted it to land on an instance that had only seen Robin once before. You can reproduce the test with JDK 25, Maven 3.6.3 or newer, and Redis on `127.0.0.1:6379`. If you need a local Redis, start one in a separate terminal.

```sh
docker run --rm -p 127.0.0.1:6379:6379 redis:7.4-alpine
```

With Redis running, build the tagged example.

```sh
git clone --branch v0.1.0 --depth 1 https://github.com/timothyjulian/RedBeanLimiter.git
cd RedBeanLimiter
mvn verify "-Dredbean.test.redis-port=6379"
```

From the repository root, start the catalog in two terminals. Leave both running.

```sh
# First terminal
java -jar example/target/redbeanlimiter-example-0.1.0.jar --server.port=8080
```

```sh
# Second terminal
java -jar example/target/redbeanlimiter-example-0.1.0.jar --server.port=8081
```

Once both instances are ready, run this Bash loop. It alternates ports and prints the HTTP status for each request.

```sh
for port in 8080 8081 8080 8081; do
  curl -sS -o /dev/null -w "$port %{http_code}\n" \
    -H 'X-Demo-Reader: robin' "http://127.0.0.1:$port/catalog"
done
```

---

## 📊 Result {#result}

With a fresh ten-second window, Robin gets three successful calls **in total** across the two ports.

```text
8080 200
8081 200
8080 200
8081 429
```

- 🛑 **Robin has to wait.** Port 8081 rejects the fourth call and sends `Retry-After`. Sam can still get `200` from that same instance during Robin’s wait.
- 🎛️ **The rule can change mid-window.** The integration test raises the limit from three to four on the second instance. Robin’s next call there succeeds, and the one after it gets `429`. The three permits already spent still count. [Two-instance catalog test](https://github.com/timothyjulian/RedBeanLimiter/blob/v0.1.0/example/src/test/java/io/github/timothyjulian/redbeanlimiter/example/CatalogExampleTest.java)
- 🏁 **The last permit goes to one caller.** In the concurrency test, two Redis clients submitted 32 calls against a quota of seven. Seven got through and 25 received a retry duration. [Redis concurrency test](https://github.com/timothyjulian/RedBeanLimiter/blob/v0.1.0/starter/src/test/java/io/github/timothyjulian/redbeanlimiter/autoconfigure/RedisFixedWindowTest.java)

The v0.1.0 release run passed all 26 tests, including both catalog integration tests. [Release test run](https://github.com/timothyjulian/RedBeanLimiter/actions/runs/46473588086)

---

## 🛠️ Use it in your own app {#using-the-starter-in-your-own-app}

Version 0.1.0 targets Spring Boot 4.1.3 on JDK 25. Set up GitHub Packages authentication, add the starter to your `pom.xml`, and point `spring.data.redis.host` and `spring.data.redis.port` at your Redis server. [Maven repository and authentication settings](https://github.com/timothyjulian/RedBeanLimiter/blob/v0.1.0/README.md#install-from-github-packages)

```xml
<dependency>
    <groupId>io.github.timothyjulian</groupId>
    <artifactId>redbeanlimiter-spring-boot-starter</artifactId>
    <version>0.1.0</version>
</dependency>
```

For a dynamic rule, implement `DynamicRateLimitSourceData`, register it with `@Component`, and name it in `@DynamicRateLimit` on a public Spring bean method, just like the catalog does. In an authenticated app, build the key from the signed-in user or tenant. Call the method through its Spring proxy. A call such as `this.catalog(reader)` inside the same bean bypasses the check.

For a fixed rule, `@RateLimit(value = "catalog", key = "#p0", permits = 3, window = "10s")` gives each reader ID passed as the first argument its own quota. You can also move the numbers to `redbeanlimiter.policies.catalog.permits` and `redbeanlimiter.policies.catalog.window` and use `@RateLimit(value = "catalog", key = "#p0")`.

One behavior is worth knowing before you pick a rule. During a Redis outage, `@RateLimit` propagates the error. With `@DynamicRateLimit`, a Redis failure or an ordinary exception fetching the quota logs a warning and lets the method run. An interrupted lookup or an invalid value such as a blank key stops the call. [Failure behavior in v0.1.0](https://github.com/timothyjulian/RedBeanLimiter/blob/v0.1.0/README.md#how-enforcement-works)

You’ll find the starter and the runnable catalog together on GitHub. 🫘 [RedBeanLimiter](https://github.com/timothyjulian/RedBeanLimiter)
