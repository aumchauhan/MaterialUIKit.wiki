# Overview
- The `MUIDatePicker` SwiftUI component provides a Material Design-style date picker with customizable appearance and behavior.

# Usage
- To use the `MUIDatePicker`, you can apply the `mUIDatePicker` view modifier to any SwiftUI view. This will present a Material Design-style date picker over the existing content.

# Parameters
- `isPresented`: A binding to control the presentation of the date picker.
- `selection`: A binding to manage the selected date.

# Example
```swift
struct ContentView: View {
    @State private var isDatePickerPresented = false
    @State private var selectedDate = Date()

    var body: some View {
        VStack {
            Button("Show Date Picker") {
                isDatePickerPresented.toggle()
            }
        }
        .muiDatePicker(isPresented: $isDatePickerPresented, selection: $selectedDate)
    }
}
```

# Preview
![Date Picker](https://github.com/aumChauhan/MaterialUIKit/assets/83302656/a5febefc-b041-407f-bc1b-54d068464ff2)
