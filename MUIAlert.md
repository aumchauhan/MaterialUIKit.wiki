# Overview
- `MUIAlert` provides a convenient way to present a MaterialUI style alert over the current view.
- `.muiAlert()` is an extension to the `View` protocol in SwiftUI, offering a modifier that can be applied to any view. This modifier presents a MaterialUI style alert with customizable parameters such as title, message, primary button title, and actions associated with primary and secondary buttons.

## Usage

- To use `MUIAlert`, apply the `muiAlert()` modifier to a SwiftUI view and provide the necessary parameters:

## Parameters

- `isPresented: Binding<Bool>`: Binding to control the presentation state of the alert.
- `title: String`: The title of the alert.
- `message: String?`: The message displayed in the alert (optional).
- `primaryButtonTitle: String`: The title of the primary (main) button.
- `primaryAction: @escaping () -> Void`: The action to be executed when the primary button is tapped.
- `secondaryButtonTitle: String?`: The title of the secondary button (optional).
- `secondaryAction: (() -> Void)?`: The action to be executed when the secondary button is tapped (optional).

## Example

```swift
struct ContentView: View {
    @State private var showAlert = false

    var body: some View {
        VStack {
            Button("Show Alert") {
                showAlert.toggle()
            }
        }
        
        // MUIAlert
        .mUIAlert(
            isPresented: $showAlert,
            title: "Alert Title",
            message: "This is a sample alert message.",
            primaryButtonTitle: "OK",
            primaryAction: {
                // Handle OK button tap
            },
            // Optionals
            secondaryButtonTitle: "Cancel",
            secondaryAction: {
                // Handle Cancel button tap
            }
        )
    }
}
```

# Preview
![Alert](https://github.com/aumChauhan/MaterialUIKit/assets/83302656/7825eff2-e7b8-44db-a79b-cbb7374fccb7)
