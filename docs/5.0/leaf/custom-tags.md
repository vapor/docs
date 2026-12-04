# Custom Tags

You can create custom Leaf tags using the [`LeafTag`](https://api.vapor.codes/leafkit/leaftag) protocol. Tags registered with `LeafViewRenderer` also conform to `Sendable`.

To demonstrate this, let's take a look at creating a custom tag `#now` that prints the current timestamp. The tag will also support a single, optional parameter for specifying the date format.

!!! tip
    Leaf escapes the output of a regular `LeafTag`. Use `UnsafeUnescapedLeafTag` only when the tag intentionally returns trusted HTML. Escape or sanitize any user input before including it in that output.

## `LeafTag`

First create a struct called `NowTag` and conform it to `LeafTag` and `Sendable`.

```swift
struct NowTag: LeafTag, Sendable {
    func render(_ ctx: LeafContext) throws -> LeafData {
        ...
    }
}
```

Now let's implement the `render(_:)` method. The `LeafContext` context passed to this method has everything we should need.

```swift
enum NowTagError: Error {
    case invalidFormatParameter
    case tooManyParameters
}

struct NowTag: LeafTag, Sendable {
    func render(_ ctx: LeafContext) throws -> LeafData {
        let formatter = DateFormatter()
        switch ctx.parameters.count {
        case 0: formatter.dateFormat = "yyyy-MM-dd HH:mm:ss"
        case 1:
            guard let string = ctx.parameters[0].string else {
                throw NowTagError.invalidFormatParameter
            }

            formatter.dateFormat = string
        default:
            throw NowTagError.tooManyParameters
        }

        let dateAsString = formatter.string(from: Date())
        return LeafData.string(dateAsString)
    }
}
```

## Configure Tag

Now that we've implemented `NowTag`, pass it in the `tags` dictionary when creating your `LeafViewRenderer`:

```swift
import Leaf
import Vapor

func makeServices(environment: Environment) -> Application.ServiceConfiguration {
    let renderer = LeafViewRenderer(environment: environment, tags: ["now": NowTag()])
    return .init(viewRenderer: .provided(renderer))
}
```

And that's it! We can now use our custom tag in Leaf.

```leaf
The time is #now()
```

## Context Properties

Use the following properties on `LeafContext` to read a tag's arguments and the template's render context.

- `parameters`: An array that contains the parameters of the tag.
- `data`: A dictionary that contains the data of the view passed to `render(_:_:)` as the context.

### Example Hello Tag

To do see how to use this, let's implement a simple hello tag using both properties.

#### Using Parameters

We can access the first parameter that would contain the name.

```swift
enum HelloTagError: Error {
    case missingNameParameter
}

struct HelloTag: LeafTag, Sendable {
    func render(_ ctx: LeafContext) throws -> LeafData {
        guard let name = ctx.parameters.first?.string else {
            throw HelloTagError.missingNameParameter
        }

        return LeafData.string("Hello \(name)")
    }
}
```

```leaf
<p>#hello("John")</p>
```

#### Using Data

We can access the name value by using the "name" key inside the data property.

```swift
enum HelloTagError: Error {
    case nameNotFound
}

struct HelloTag: LeafTag, Sendable {
    func render(_ ctx: LeafContext) throws -> LeafData {
        guard let name = ctx.data["name"]?.string else {
            throw HelloTagError.nameNotFound
        }

        return LeafData.string("Hello \(name)")
    }
}
```

```leaf
<p>#hello()</p>
```

In your route, pass the name in the render context using the renderer captured from `app.viewRenderer`.

```swift
return try await renderer.render("home", ["name": "John"])
```

## Request and Application Context

The Leaf adapter exposes `LeafContext.request` and `LeafContext.application` as optional properties. If a tag needs the request, call `for(request)` before rendering.

```swift
let renderer = app.viewRenderer

app.get("hello") { request in
    try await renderer.for(request).render("home", ["name": "John"])
}
```

For tags that need the application, call `for(app)` on a concrete `LeafViewRenderer`. To supply both values, capture the result of `for(app)` and then call `for(request)` inside the route.
