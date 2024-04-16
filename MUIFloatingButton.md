# Overview

- `MUIFloatingButton` is a SwiftUI component designed to present a Material-UI style floating action button (FAB) with customizable system symbols. 

# Usage

- You can use the `muiFloatingButton()` modifier on any SwiftUI view to add a floating action button with a specified system symbol, title, and action.

```swift
import SwiftUI
import MaterialUIKit

struct ContentView: View {
    var body: some View {
        VStack {
            Text("Hello, MaterialUIKit!")
        }
        .muiFloatingButton(systemSymbol: "plus", title: "Add") {
            print("Floating button tapped!")
        }
    }
}
```

# Parameters

- `systemSymbol`: The SF Symbol string for system-provided icons.
- `image`: Custom SwiftUI `Image` for a personalized button icon.
- `title`: Optional title for a textual label beside the button.
- `action`: The closure to execute when the button is pressed.

# Examples

Here's how you can use `muiFloatingButton` with a SFSymbol:

```swift
VStack {
    Text("Hello, MaterialUIKit!")
}
.muiFloatingButton(systemSymbol: "pencil", title: "Write") {
    print("Custom floating button tapped!")
}
```

# Preview
![Floating Button](https://github.com/aumChauhan/MaterialUIKit/assets/83302656/319a99ea-9fe7-44a8-814e-1f5fc2d2f1f9)
