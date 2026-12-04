# Leaf

Leaf is a powerful templating language with Swift-inspired syntax. You can use it to generate dynamic HTML pages for a front-end website or generate rich emails to send from an API.

## Package

Add Leaf as a dependency in your Swift package manifest and include the `Leaf` product in your application target.

!!! note "Note"
    If you created your Vapor 5 project using the template with the `--leaf` flag, Leaf is already set up for you.

```swift
// swift-tools-version:6.4
import PackageDescription

let package = Package(
    name: "MyApp",
    platforms: [
        .macOS(.v27)
    ],
    dependencies: [
        .package(url: "https://github.com/vapor/vapor.git", from: "5.0.0-beta.6"),
        .package(url: "https://github.com/vapor/leaf.git", from: "5.0.0-beta.2"),
    ],
    targets: [
        .target(name: "App", dependencies: [
            .product(name: "Vapor", package: "vapor"),
            .product(name: "Leaf", package: "leaf"),
        ]),
        // Other targets
    ]
)
```

## Configure

Provide a `LeafViewRenderer` in the application's service configuration. In the Vapor 5 template, `makeServices(environment:)` lives in `configure.swift`.

```swift
import Leaf
import Vapor

func makeServices(environment: Environment) -> Application.ServiceConfiguration {
    .init(viewRenderer: .provided(LeafViewRenderer(environment: environment)))
}
```

Pass the configuration to the `services` parameter when creating your `Application`. The provided renderer is then available as `app.viewRenderer`.

!!! warning
    For Leaf to be able to find the templates when running from Xcode, you must set the [custom working directory](../getting-started/xcode.md#custom-working-directory) for your Xcode workspace.

### Cache for Rendering Pages

Leaf caches compiled templates by default outside the `.development` environment. During development, edits take effect on the next render. In production, restart the application to pick up changes when using the default cache.

## Folder Structure

Once you have configured Leaf, you will need to ensure you have a `Views` folder to store your `.leaf` files in. By default, Leaf expects the views folder to be a `./Resources/Views` relative to your project's root.

You will also likely want to enable Vapor's [`FileMiddleware`](https://api.vapor.codes/vapor/filemiddleware) to serve files from your `/Public` folder if you plan on serving Javascript and CSS files for instance.

```
VaporApp
├── Package.swift
├── Resources
│   ├── Views
│   │   └── hello.leaf
├── Public
│   ├── images (images resources)
│   ├── styles (css resources)
└── Sources
    └── ...
```

## Rendering a View

Now that Leaf is configured, let's render your first template. Inside of the `Resources/Views` folder, create a new file called `hello.leaf` with the following contents:

```leaf
Hello, #(name)!
```

!!! tip
    If you're using VSCode as your code editor, we recommend installing the Vapor extension to enable syntax highlighting: [Vapor for VS Code](https://marketplace.visualstudio.com/items?itemName=Vapor.vapor-vscode).

Then register a route in `routes.swift` or a controller to render the view.

```swift
let renderer = app.viewRenderer

app.get("hello") { _ in
    try await renderer.render("hello", ["name": "Leaf"])
}
```

This uses Vapor's `ViewRenderer` interface, so you can supply a different renderer in your tests. If your custom tags need the request, scope the renderer as shown in [Custom Tags](custom-tags.md#request-and-application-context).

Open your browser and visit `/hello`. You should see `Hello, Leaf!`. Congratulations on rendering your first Leaf view!
