# Overview
- A SwiftUI button designed for floating action button (FAB) functionality with various initialization options. MUIIconButton provides the flexibility to create circular icon buttons with different styles, allowing you to choose from elevated, filled, tonal, or secondary background styles.

# Usage
- To use `MUIFloatingButton`, create an instance by choosing the appropriate initialization option based on your design preferences.

# Parameters
- `systemSymbol`: SF Symbol string for system-provided icons.
- `image`: Custom SwiftUI `Image` for a personalized button icon.
- `title`: Optional title for a textual label beside the button.
- `action`: The closure to execute when the button is pressed.

# Example
```swift
// Example with SF Symbol
MUIFloatingButton(systemSymbol: "plus", title: "Add") {
    // Action to perform when the button is pressed
}


// Example with custom image
MUIFloatingButton(image: "customIcon", title: "Custom") {
    // Action to perform when the button is pressed
}
```

# Preview
![Floating Button](https://github.com/aumChauhan/MaterialUIKit/assets/83302656/319a99ea-9fe7-44a8-814e-1f5fc2d2f1f9)
