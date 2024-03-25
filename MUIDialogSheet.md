# Overview
- `MUIDialogSheet` provides a convenient way to present a MaterialUI style dialog sheet over the current view.
- `.muiDialogSheet()` is an extension to the `View` protocol in SwiftUI, offering a modifier that can be applied to any view. This modifier presents a MaterialUI style dialog sheet.

## Usage
- To use `MUIDialogSheet`, apply the `muiDialogSheet` modifier to a SwiftUI view and provide the necessary parameters:

# Parameters
- `isPresented: Binding<Bool>`: Binding to control the presentation state of the dialog sheet.
- `content: View`: A view content to be displayed in the dialog sheet.

## Example

```swift
struct ContentView: View {
    @State private var showDialogSheet = false

    var body: some View {
        VStack {
            Button("Show dialog sheet") {
                showDialogSheet.toggle()
            }
        }
        
        // MUIDialogSheet
        .muiDialogSheet(isPresented: $showDialogSheet) {
            Text("Dialog sheet content")
        }
    }
}
```

# Preview
![Dialog Sheet](https://github.com/aumChauhan/MaterialUIKit/assets/83302656/59572e93-0241-46a4-816f-b01803ef0292)


