# Overview
- The `MUISegmentedControl` SwiftUI component provides a segmented control in Material-UI style.

# Usage
- To use the `MUISegmentedControl`, create an instance of it by passing a collection of elements, a key path to uniquely identify each element, and a binding to the currently selected element. Customize the appearance of each segment using the `content` closure.

# Parameters

- `data`: A collection of elements to display in the segmented control.
- `id`: A key path to a property on each element to uniquely identify them.
- `selectedItem`: A binding to the currently selected element in the segmented control.
- `content`: A closure that returns the content view for a given element.

# Example

```swift
struct ContentView: View {
    @State private var items: [String] = ["Item 1", "Item 2", "Item 3"]
    @State private var selection = "Option 1"

    var body: some View {
        MUISegmentedControl(items, id: \.self, selectedItem: $selection) { item in
            Text(item)
                .padding(10)
        }
    }
}
```

# Preview
![Segmented Control](https://github.com/aumChauhan/MaterialUIKit/assets/83302656/5a3348ce-0f71-4286-a18b-aa7e53c879da)
