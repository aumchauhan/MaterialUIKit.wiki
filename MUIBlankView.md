# Overview

- `MUIBlankView` is a SwiftUI view that provides a blank view with default MaterialUIKit styling. This includes background and padding to maintain a consistent MaterialUI appearance in your application.

# Usage

- To use `MUIBlankView`, you can embed any content within it, and it will automatically apply MaterialUIKit styling.

```swift
import SwiftUI
import MaterialUIKit

struct ContentView: View {
    var body: some View {
        MUIBlankView {
            Text("This is a blank view with MaterialUIKit styling.")
        }
    }
}
```

# Parameters
- `content`: The content to be wrapped inside the blank view.

> `MUIBlankView` is designed to maintain a consistent look and feel with other MaterialUIKit components. It's ideal for creating empty views with MaterialUI styling for various purposes in your SwiftUI application.