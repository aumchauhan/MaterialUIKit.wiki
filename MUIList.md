# Overview
- `MUIList` is a SwiftUI view that provides a MaterialUI-styled list with various visual styles. The `MUIList` view is designed to display a collection of elements with different visual styles such as plain, inset, or insetGrouped.

# Parameters
- `listStyle:`: The style of the list, such as `.plain`, `.inset`, or `.insetGrouped`.
- `content:`: A closure that returns the content view for a given element.

# Example

```swift
struct ContentView: View {
    var body: some View {
        MUIList(listStyle: .insetGrouped) { in
            Text("item_1")
            Text("item_2")
        }
        
        // OR 
        
        MUIList() {
            Text("item_1")
            Text("item_2")
        }
    }
}
```

# Preview
![List2](https://github.com/aumChauhan/MaterialUIKit/assets/83302656/8a91434c-b1f8-415e-a5d6-804e78efe394)
