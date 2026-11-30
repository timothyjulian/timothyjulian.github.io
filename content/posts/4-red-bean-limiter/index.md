---
title: "Sharing a rate limit across Spring Boot instances with RedBeanLimiter"
date: 2026-12-01T00:34:00+07:00
draft: false
description: "How RedBeanLimiter uses Redis to enforce a fixed-window quota on Spring bean methods, with a two-instance catalog example."
summary: "Send four requests to two copies of a Spring Boot catalog and see why the fourth gets HTTP 429. Both copies count against the same Redis quota."
slug: "red-bean-limiter"
tags: ["java", "redis", "system design"]
---

Suppose my catalog gives each reader three requests every ten seconds. If I keep a counter in each of two application instances, Robin can get six requests through by alternating between them. I built RedBeanLimiter so I can put the rule on a Spring bean method and have both instances count against the same quota in Redis.

## Who shares a quota?

The example catalog has two endpoints. On `/catalog/featured`, everyone shares two calls per ten seconds. The whole rule fits on the controller method.

```java
@GetMapping("/catalog/featured")
@RateLimit(value = "featured", permits = 2, window = "10s")
public List<String> featured() {
    return List.of("Juniper lamp");
}
```

On `/catalog`, Robin and Sam each get their own three calls. This method uses `@DynamicRateLimit` so the application can decide whose allowance to use and how large it should be.

```java
@GetMapping("/catalog")
@DynamicRateLimit(sourceContext = "catalog", source = CatalogRateLimitSourceData.class)
public List<String> catalog(@RequestHeader("X-Demo-Reader") String reader) {
    return List.of("Juniper lamp", "Fern bookshelf");
}
```

For each call, `CatalogRateLimitSourceData` turns the demo reader header into a Redis key and reads the current limit and window from Spring configuration. Both instances produce the same key for Robin. Sam gets a different one. In an authenticated service, I’d derive that key from the signed-in user. [Catalog quota source](https://github.com/timothyjulian/RedBeanLimiter/blob/v0.1.0/example/src/main/java/io/github/timothyjulian/redbeanlimiter/example/CatalogRateLimitSourceData.java)

## Try the fourth request

The v0.1.0 example uses JDK 25, Maven 3.6.3 or newer, and Redis on `127.0.0.1:6379`. If you need a local Redis for the demo, start one with Docker in a separate terminal.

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

Once both are ready, run this loop in a shell such as Bash. It prints the port and HTTP status for four quick requests from Robin.

```sh
for port in 8080 8081 8080 8081; do
  curl -sS -o /dev/null -w "$port %{http_code}\n" \
    -H 'X-Demo-Reader: robin' "http://127.0.0.1:$port/catalog"
done
```

```text
8080 200
8081 200
8080 200
8081 429
```

The second instance has seen Robin only twice, yet it rejects the fourth call. Use `curl -i` to see the `Retry-After` header on the rejection. It gives the remaining wait rounded up to whole seconds. A request from Sam can still get `200` during Robin’s wait. The release tests check this sequence against two running instances and Redis. [Two-instance test](https://github.com/timothyjulian/RedBeanLimiter/blob/v0.1.0/example/src/test/java/io/github/timothyjulian/redbeanlimiter/example/CatalogExampleTest.java) · [Release test run](https://github.com/timothyjulian/RedBeanLimiter/actions/runs/46473588086)

## How Redis decides who gets the last call

Robin’s first admitted call creates a counter with a ten-second expiration. Each later admission increments that counter and keeps its original expiration. Redis runs the check and increment in one Lua script, so two instances racing for the last permit can’t both take it. When the fourth call finds all three permits spent, the script returns the time left on the key. The starter throws `RateLimitExceededException`, and the catalog’s exception handler turns that into HTTP `429`. [Redis script](https://github.com/timothyjulian/RedBeanLimiter/blob/v0.1.0/starter/src/main/resources/redbeanlimiter/acquire.lua)

This is a fixed window. Robin can spend the last two permits just before the key expires and another three just after. Raising the dynamic limit from three to four makes a fourth permit available in the current window. Changing the duration takes effect when the next window starts.

## Using the starter in your own app

Version 0.1.0 targets Spring Boot 4.1.3 on JDK 25. Add `io.github.timothyjulian:redbeanlimiter-spring-boot-starter:0.1.0` to your Maven project and point Spring Data Redis at your Redis server. GitHub Packages requires authentication to download the starter. The tagged guide includes the repository and Maven settings. [Installation guide](https://github.com/timothyjulian/RedBeanLimiter/blob/v0.1.0/README.md#install-from-github-packages)

For a per-reader rule with fixed limits, `@RateLimit(value = "catalog", key = "#p0", permits = 3, window = "10s")` uses the method’s first argument as the reader key. To keep the numbers in configuration, use `@RateLimit(value = "catalog", key = "#p0")` and set `redbeanlimiter.policies.catalog.permits` and `redbeanlimiter.policies.catalog.window`. Put the annotation on a public bean method and call it through the Spring proxy. A call such as `this.catalog(reader)` inside the same bean bypasses the check.

One difference matters during an outage. With `@RateLimit`, a Redis error reaches the caller. With `@DynamicRateLimit`, a Redis failure or an ordinary exception while looking up the quota logs a warning and lets the method run. An interrupted lookup or an invalid value, such as a blank key, stops the call. That choice determines whether readers can still use the catalog while Redis is down. [v0.1.0 enforcement behavior](https://github.com/timothyjulian/RedBeanLimiter/blob/v0.1.0/README.md#how-enforcement-works)
