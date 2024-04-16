# Overview

- `MUIRadioButtonGroup` is a SwiftUI view designed to present a collection of items in a radio button form within a single section, following the MaterialUI style.

# Parameters

- `data`: A collection of elements to display as radio-button options.
- `id`: A key path to a property on each element to uniquely identify them.
- `selectedItem`: A binding to the currently selected element in the radio-button options.
- `content`: A closure that returns the content view for each element.

# Example

- Here's an example demonstrating how to use `MUIRadioButtonGroup` with a collection of strings:

```swift
import SwiftUI
import MaterialUIKit

struct ContentView: View {
    @State private var selectedOption: String = "Option 1"
    
    let options = ["Option 1", "Option 2", "Option 3"]
    
    var body: some View {
        MUIRadioButtonGroup(options, id: \.self, selectedItem: $selectedOption) { option in
            Text(option)
        }
        .padding()
    }
}
```

> It's recommended to use `MUIList` as a container for `MUIRadioButtonGroup` to achieve a different styling and layout options.

# Preview 
![RadioButtonsPreview](https://github.com/aumChauhan/MaterialUIKit/assets/83302656/09a64cd5-2667-4f90-9e00-4b7a1af679e1)
