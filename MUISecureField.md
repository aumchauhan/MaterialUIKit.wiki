# Overview
- The `MUISecureField` SwiftUI component provides a Material Design-style secure field with customizable appearance and behavior.

# Usage
- To use the `MUISecureField`, you can instantiate it with different parameters based on your needs. Below are the available initializers:

## Basic Usage

```swift
MUISecureField("Password", text: $password)
```

## With System Symbol

```swift
MUISecureField(systemSymbol: "lock", "Password", text: $password)
```

## With System Symbol and Custom Background

```swift
MUISecureField(systemSymbol: "lock", "Password", text: $password, .blue)
```

# Parameters
- `text`: A binding to the text value of the secure field.
- `systemSymbol`: System symbol for the secure field (optional).
- `titleKey`: Title key for the secure field.
- `background`: Custom background color for the secure field (optional).

# Example

```swift
struct ContentView: View {
    @State private var password = ""

    var body: some View {
        VStack {
            MUISecureField("Password", text: $password)
                .padding()
        }
    }
}
```

# Preview
![TextField   Securefield](https://github.com/aumChauhan/MaterialUIKit/assets/83302656/586fe3ff-8700-40a2-8f28-1d0ff26eb3e1)
