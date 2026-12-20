# Valkey

[Valkey](https://valkey.io) is a fork of Redis v7.2.4 with additional features and improvements.
It is backed by the Linux Foundation, ensuring it will remain open source forever.

[`VaporValkey`](https://github.com/vapor/valkey) is an integration between Vapor and [**valkey-swift**](https://github.com/valkey-io/valkey-swift), which is the underlying driver that communicates with both Valkey and Redis (up to v7.2.4).
It allows you to use a Valkey or Redis database as a cache and session store within a Vapor application.

!!! note
    All of the capabilities of Valkey and Redis are provided by **valkey-swift**.
    We highly recommend being familiar with its documentation.
    
    _Links are provided where appropriate._

## Package

The first step to using `VaporValkey` is adding it and **valkey-swift** as dependencies to your project in your Swift package manifest.

```swift
dependencies: [
    // ...
    .package(url: "https://github.com/vapor/valkey.git", from: "2.0.0-beta.2"),
    .package(url: "https://github.com/valkey-io/valkey-swift.git", from: "1.6.0"),
],
targets: [
    .target(name: "App", dependencies: [
        // ...
        .product(name: "VaporValkey", package: "vapor-valkey"),
        .product(name: "Valkey", package: "valkey-swift"),
    ])
]
```

## Configure

[`ValkeyClient`](https://swiftpackageindex.com/valkey-io/valkey-swift/documentation/valkey/valkeyclient) and [`ValkeyClusterClient`](https://swiftpackageindex.com/valkey-io/valkey-swift/documentation/valkey/valkeyclusterclient) use a connection pool, and there are several options to configure individual connections as well as the pools themselves.

The bare minimum required for configuring a Valkey client is to provide a URL to connect to.
You can then add it to your Vapor application as a cache and/or session store.

```swift
import Valkey
import Vapor
import VaporValkey

let valkeyClient = ValkeyClient(.hostname("localhost"))

let app = try Application(
    services: .init(
        cache: .valkey(valkeyClient),
        sessionDriver: .valkey(valkeyClient)
    )
)

app.addService(valkeyClient)
```

Adding the client as a service to the `Application` ensures that its lifecycle is managed by Vapor, meaning it will be started when the application starts and stopped when the application shuts down.

Alternatively, you can run the client yourself, for example using `async let` or a `TaskGroup`.

```swift
async let _ = valkeyClient.run()
```

The `Application`'s cache and session services can accept either a [`ValkeyClient`](https://swiftpackageindex.com/valkey-io/valkey-swift/documentation/valkey/valkeyclient) or a [`ValkeyClusterClient`](https://swiftpackageindex.com/valkey-io/valkey-swift/documentation/valkey/valkeyclusterclient).
For more information about these clients and their configuration, see the [**valkey-swift** documentation](https://swiftpackageindex.com/valkey-io/valkey-swift/documentation/valkey).

You can also use a [`ValkeyConnection`](https://swiftpackageindex.com/valkey-io/valkey-swift/documentation/valkey/valkeyconnection) instead, or anything that conforms to [`ValkeyClientProtocol`](https://swiftpackageindex.com/valkey-io/valkey-swift/documentation/valkey/valkeyclientprotocol).

## Sending a Command

After configuring and running the Valkey client, you can pass it to your controllers and use it to interact with your Valkey instance in route handlers.
Any client conforming to `ValkeyClientProtocol` can issue [Valkey commands](https://valkey.io/commands/).

```swift
import Valkey
import Vapor
import VaporMacros

@Controller
struct ExampleController {
    let valkeyClient: any ValkeyClientProtocol

    @GET("example")
    func example(req: Request) async throws -> String {
        try await valkeyClient.set("my_key", value: "my_value")

        let value: RESPBulkString? = try await valkeyClient.get("my_key")
        if let value {
            return String(value)
        } else {
            return "Value not found"
        }
    }
}
```

## Pub/Sub Mode

Valkey and Redis support [Pub/Sub](https://valkey.io/topics/pubsub/), which lets a connection listen to specific "_channels_" and run closures when those channels publish a "_message_" (a data value).

A subscription has a defined lifecycle:

1. **subscribe**: invoked once when the subscription first starts
1. **message**: invoked zero or more times as messages are published to the subscribed channels
1. **unsubscribe**: invoked once when the subscription ends, either by request or if the connection is lost

Use `subscribe(to:process:)` to subscribe to one or more channels and receive each message published to those channels as an `AsyncSequence`.
When the closure exits, the Valkey client sends the corresponding `UNSUBSCRIBE` messages.

```swift
import Valkey

try await valkeyClient.subscribe(to: ["channel"]) { subscription in
    for try await item in subscription {
        print(item.channel)
        print(String(item.message))
    }
}

try await valkeyClient.publish(channel: "channel", message: "Hello, World!")
```

See the **valkey-swift** documentation on [pub/sub](https://swiftpackageindex.com/valkey-io/valkey-swift/documentation/valkey/pubsub) to learn more about subscription features and usage patterns.

## Sessions

Valkey and Redis can act as storage providers for caching session data such as user credentials.

Here's a quick example:

```swift
import HTTPTypes
import Valkey
import Vapor
import VaporValkey

// Configure and run the Valkey client as a session driver, as shown above

app.middleware.use(app.sessionsMiddleware)

app.get("set", ":value") { req -> HTTPResponse.Status in
    req.session.data["name"] = req.parameters.get("value")
    return .ok
}

app.get("get") { req -> String in
    req.session.data["name"] ?? "n/a"
}

app.get("del") { req -> HTTPResponse.Status in
    req.session.destroy()
    return .ok
}
```

Each session is stored using a key that is constructed by combining a prefix, by default `"vvs-"` (**V**apor **V**alkey **S**essions), and 32 random base64-encoded bytes.
You can customize the prefix if needed by configuring the session driver service accordingly.

```swift
import Valkey
import Vapor
import VaporValkey

let app = try Application(services: .init(sessionDriver: .valkey(valkeyClient, keyPrefix: "my-prefix-")))
```

You can also provide JSON encoders and decoders to customize how session data is serialized and deserialized, or to reuse existing coders in your application.

## Cache

You can also use Valkey as a cache driver for your Vapor application.
Set up the cache service in your `Application` as shown above, then use it to store and retrieve cached data.

```swift
import Valkey
import Vapor
import VaporValkey

let valkeyClient = ValkeyClient(.hostname("localhost"))
let app = try Application(services: .init(cache: .valkey(valkeyClient)))
app.addService(valkeyClient)

// Start the application to also start the client

try await app.cache.set("key", to: "value", expiresIn: nil)
print(try await app.cache.get("key", as: String.self))
try await app.cache.delete("key")
```

When setting up the Valkey cache driver, you can also provide custom JSON encoders and decoders if needed, similar to how you would configure the session driver.
