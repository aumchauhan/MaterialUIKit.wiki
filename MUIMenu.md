# Overview
The `MUIMenu` component provides a simple and elegant way to create menus in your SwiftUI app, following the Material Design language.

# Usage
- To use `MUIMenu` in your SwiftUI views, you can create instances of the `MUIMenu`, providing custom content and label views. You can also customize the activation state of the menu using bindings.

# Parameters
- `isActive`: A binding to a Boolean value that indicates whether the menu is active.
- `title`: A string representing the title of the menu button.
- `content`: A closure that returns the content view for the menu.
- `label`: A closure that returns the label view for the menu.

# Example
```swift
MUIMenu(
    isActive: $isMenuActive,
    content: {
        MUIMenuLabel(systemImage: "heart.fill", "Like")
        MUIMenuLabel(systemImage: "gear", "Settings")
    },
    label: {
        // Your menu label
        Text("Menu")
    }
)
```
---

# MUIMenuLabel
- The `MUIMenuLabel` component is a SwiftUI view used to create a custom label for a `MUIMenu`.

## Usage
To use MUIMenuLabel, simply create instances of the `MUIMenuLabel struct, providing a system image name and a title.

## Parameters
- `systemImage`: The name of the system image.
- `title`: The title displayed next to the system image.

## Example

```swift
MUIMenuLabel(systemImage: "gear", "Settings")
```

# Preview
![Menu](https://github.com/aumChauhan/MaterialUIKit/assets/83302656/aa502ac2-8d1b-4f81-ac0a-5d7fb45fd358)
