# Overview
- `MUISwitch` is a SwiftUI view representing a MaterialUI style switch.it provides a custom-styled switch with a MaterialUI design, offering a unique appearance for toggling between states.

# Usage
- To use `MUISwitch`, create an instance by providing the title and a binding to a boolean value that determines the on/off state of the switch.

# Parameters
- `title: String`: The title of the switch.
- `isOn: Binding<Bool>`: A binding to a boolean value that determines the on/off state of the switch.

# Example

```swift
MUISwitch("Enable Feature", isOn: $isEnabled)
    .tint(MaterialUI.tint.accent())
    .padding()
```

# Preview
![Switch](https://github.com/aumChauhan/MaterialUIKit/assets/83302656/dfe23417-dca9-45aa-8547-46238842b216)

