# Overview
- The `MUITimePicker` SwiftUI component provides a Material Design-style time picker with customizable appearance and behavior.

# Usage
- To use the `MUITimePicker`, you can add the `muiTimePicker()` modifier to any SwiftUI view. 

# Parameters
- `isPresented`: A binding to control the presentation of the time picker.
- `selection`: A binding to manage the selected date.

# Example
```swift
struct ContentView: View {
    @State private var isTimePickerPresented = false
    @State private var selectedTime = Date()

    var body: some View {
        VStack {
            Button("Select Time") {
                isTimePickerPresented.toggle()
            }
        }
        .muiTimePicker(isPresented: $isTimePickerPresented, selection: $selectedTime)
    }
}
```

# Preview

![TimePicker](https://github.com/aumChauhan/MaterialUIKit/assets/83302656/0b053e27-c2ee-42e2-bc3b-55f597714223)
