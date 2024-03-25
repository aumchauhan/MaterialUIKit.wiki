# Overview
- The `MUIProgressView` SwiftUI component represents a MaterialUI-style progress view with customizable line width.

# Usage
- To use the `MUIProgressView`, create an instance of it and include it in your SwiftUI view. You can create a progress view with the default line width or specify a custom line width.

```swift
MUIProgressView() // Default line width
```

```swift
MUIProgressView(lineWidth: 5) // Custom line width
```

# Parameters

- `lineWidth`: A CGFloat representing the stroke width of the progress view. Use it to customize the thickness of the progress indicator's stroke. Default is 3.

# Example

```swift
struct ContentView: View {
    var body: some View {
        VStack {
            Text("Loading...")
            MUIProgressView()
        }
    }
}
```

# Preview
![Progress View](https://github.com/aumChauhan/MaterialUIKit/assets/83302656/213e9200-74d5-4cce-b31b-4730d657aea5)
