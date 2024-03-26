# Overview
- `MUISnackbar` provides a customizable MaterialUI style snackbar that can be displayed at the bottom of the screen.
- `.muiSnackbar()` is an extension to the `View` protocol in SwiftUI, offering a modifier that can be applied to any view. This modifier presents a MaterialUI style snackbar with customizable parameters such as message, duration, and an optional primary action button.

# Usage
- To use `MUISnackbar`, apply the `muiSnackbar()` modifier to a SwiftUI view and provide the necessary parameters:

# Parameters
- `isPresented: Binding<Bool>`: Binding to control the presentation state of the snackbar.
- `message: String`: The message displayed in the snackbar.
- `duration: Double?`: The duration (in seconds) for which the snackbar is visible before automatically toggling off (optional, default is 5 seconds).
- `primaryButtonTitle: String?`: The title of the primary (main) button (optional).
- `primaryAction: (() -> Void)?`: The action to be executed when the primary button is tapped (optional).

# Example
```swift
struct ContentView: View {
    @State private var showSnackbar = false

    var body: some View {
        VStack {
            Button("Show Snackbar") {
                showSnackbar.toggle()
            }
        }
        
        // MUISnackbar
        .muiSnackbar(
            isPresented: $showSnackbar,
            message: "This is a sample snackbar message.",
            duration: 3,
            primaryButtonTitle: "Dismiss",
            primaryAction: {
                // Handle dismiss button tap
            }
        )
    }
}
```

# Preview
![Snackbar](https://github.com/aumChauhan/MaterialUIKit/assets/83302656/b5da60c0-2ba2-4e44-8707-349243ede6a1)
