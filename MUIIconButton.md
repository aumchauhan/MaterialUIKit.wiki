# Overview
- `MUIIconButton` provides the flexibility to create circular icon buttons with different styles, allowing you to choose from elevated, filled, tonal, or secondary background styles.

# Usage
- To use `MUIIconButton`, create an instance by choosing the appropriate style based on your design preferences.

# Parameters
- `systemSymbol: String?`: SF Symbol string for system-provided icons.
- `image: String?`: String representing the name of a custom image.
- `style: MUIIconButtonStyle`: The style of the button, defined by `MUIIconButtonStyle`.
- `action: () -> Void`: The closure to execute when the button is pressed.

# Example

```swift
// Example with SF Symbol
MUIIconButton(systemSymbol: "heart.fill", style: .elevated) {
    // Action to perform when the button is pressed
}

// Example with custom image
MUIIconButton("customImage", style: .filled) {
    // Action to perform when the button is pressed
}
```

# Preview
![Icon Button](https://github.com/aumChauhan/MaterialUIKit/assets/83302656/bf5781eb-0410-4e23-9c81-67251d580f51)
