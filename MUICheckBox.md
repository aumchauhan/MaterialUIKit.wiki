# Overview
- `MUICheckbox` provides a checkbox with a clean and modern MaterialUI design. It allows users to toggle between the checked and unchecked states by tapping the checkbox.

# Usage
- To use `MUICheckbox`, create an instance by providing the necessary parameters.

# Parameters
- `title: String`: The title of the checkbox.
- `isOn: Binding<Bool>`: A binding to a boolean value that determines the on/off state of the checkbox.

# Example

```swift
@State private var isChecked: Bool = false

MUICheckbox("Enable Feature", isOn: $isChecked)
    .padding()
```

# Preview
![Checkbox](https://github.com/aumChauhan/MaterialUIKit/assets/83302656/b46666d1-6da4-4e25-b921-a54e11f3562a)

