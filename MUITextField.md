# Overview
- The `MUITextField` SwiftUI component provides a Material Design-style text field with customizable appearance and behavior.

# Usage
- To use the `MUITextField`, you can instantiate it with different parameters based on your needs. Below are the available initializers:

## Basic Usage

```swift
MUITextField("Username", text: $username)
```

## With System Symbol

```swift
MUITextField(systemSymbol: "person", "Username", text: $username)
```

## With System Symbol and Custom Background

```swift
MUITextField(systemSymbol: "person", "Username", text: $username, background: .green)
```

# Parameters

- `text`: A binding to the text value of the text field.
- `systemSymbol`: System symbol for the text field (optional).
- `titleKey`: Title key for the text field.
- `background`: Custom background color for the text field (optional).

# Example

```swift
struct ContentView: View {
    @State private var username = ""

    var body: some View {
        VStack {
            MUITextField("Username", text: $username)
             .padding()
        }
    }
}
```

# Preview
![TextField   Securefield](https://github.com/aumChauhan/MaterialUIKit/assets/83302656/8cb1585a-f307-4303-95d8-7418bbe21f48)
