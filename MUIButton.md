# Overview
- The `MUIButton` SwiftUI component provides a versatile button with various styles to suit different design needs.

# Usage
- To use the MUIButton, you can create an instance of it by providing a title, style, and an action closure.

# Parameters
- `title`: The text to display on the button.
- `style`: The style of the button.
- `action`: The closure to execute when the button is pressed.

# MUIButtonStyle
Enumeration representing different styles for the `MUIButton`

- `.elevated`: A button with an elevated background and rounded corners.
- `.filled`: A button with a filled background and rounded corners.
- `.tonal`: A button with a tonal background and rounded corners.
- `.outline`: A button with an outlined border and rounded corners.
- `.text`: A text-only button with no background.
- `.elevatedInfinity`: A button with an elevated background and rounded corners, occupying full available width.
- `.filledInfinity`: A button with a filled background and rounded corners, occupying full available width.
- `.tonalInfinity`: A button with a tonal background and rounded corners, occupying full available width.
- `.outlineInfinity`: A button with an outlined border and rounded corners, occupying full available width.

# Example

```swift
MUIButton("Title", action: {
    // Action
})

MUIButton("Title", style: .elevated, action: {
    // Action
})
```

# Preview
![Button](https://github.com/aumChauhan/MaterialUIKit/assets/83302656/413fe97a-cc86-46e6-a262-74e06b9b7367)
