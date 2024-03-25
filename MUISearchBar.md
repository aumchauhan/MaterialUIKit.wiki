# Overview
- The `MUISearchBar` SwiftUI component represents a MaterialUI-style search bar with a customizable placeholder and search text binding.

# Usage
- To use the `MUISearchBar`, create an instance of it and include it in your SwiftUI view. You can create a search bar with the default placeholder text or specify a custom placeholder text.

```swift
MUISearchBar(searchText: $searchText, action)
```

```swift
MUISearchBar("Find items", searchText: $searchText, action)
```

# Parameters

- `searchText`: A binding to the text that the user enters into the search bar.
- `action`: A closure to execute when the user triggers the search action.
- `placeholder`: A String representing the placeholder text to display when the search bar is empty. Default is "Search".

# Example

```swift
struct ContentView: View {
    @State private var searchText = ""

    var body: some View {
        MUISearchBar(searchText: $searchText) {
            // Perform search action here
            print("Searching for: \(searchText)")
        }
    }
}
```

# Preview
![Search Bar](https://github.com/aumChauhan/MaterialUIKit/assets/83302656/94bddc49-7fc5-4d8d-8c16-560092795b6d)
